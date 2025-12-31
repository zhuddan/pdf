<script setup>
import 'pdfjs-dist/build/pdf.worker.entry'
import { getDocument } from 'pdfjs-dist/legacy/build/pdf.js'
import { sleep } from '@/utils'

/**
 * @typedef {import("pdfjs-dist/types/src/display/api").PDFDocumentProxy} PDFDocumentProxy
 */

const props = defineProps({
  url: {
    type: String,
    default: '',
  },
})

/**
 * @type {import('vue').Ref<HTMLCanvasElement[] | undefined>}
 */
const canvasRef = ref()

/**
 * 当前渲染的总页数
 * @type {import('vue').Ref<number>}
 */
const numPages = ref(0)

/**
 * 加载状态
 * @type {import('vue').Ref<boolean>}
 */
const loading = ref(false)

/**
 * 是否出错
 * @type {import('vue').Ref<boolean>}
 */
const isError = ref(false)

/**
 * 错误信息
 * @type {import('vue').Ref<string>}
 */
const errorMsg = ref('')

/**
 * 重新加载 PDF
 */
async function update() {
  const loadingTask = getDocument(props.url)
  loading.value = true
  isError.value = false

  loadingTask.promise
    .then(async (pdf) => {
      for (let pageNum = 1; pageNum <= pdf.numPages; pageNum++) {
        numPages.value = pageNum
        await nextTick()

        if (canvasRef.value && canvasRef.value.length) {
          if (pageNum % 10 === 0) await sleep()
          await render(pdf, pageNum)
        }
      }
    })
    .catch((e) => {
      errorMsg.value = e.message
      isError.value = true
      numPages.value = 0
    })
    .finally(() => {
      loading.value = false
    })
}

/**
 * 渲染单页 PDF
 * @param {PDFDocumentProxy} pdf
 * @param {number} pageNum
 */
async function render(pdf, pageNum) {
  const canvas = canvasRef.value[pageNum - 1]
  const page = await pdf.getPage(pageNum)

  const scale = 4
  const viewport = page.getViewport({ scale })
  const ctx = canvas.getContext('2d')

  canvas.height = viewport.height
  canvas.width = viewport.width

  page.render({
    canvasContext: ctx,
    viewport,
  })
}

watch(() => props.url, update, { immediate: true })
</script>
