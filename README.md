1. 下载  "pdfjs-dist": "^3.8.162",

```bash
npm install pdfjs-dist@3.8.162
```

2. 修改你刚刚的请求

```js
const url = ref(null);

axios.get('path/to/pdf/file.pdf', { responseType: 'blob' })
  .then(response => {
    const pdfData = response.data;
    url.value = URL.createObjectURL(pdfData);
  })
  .catch(error => {
    console.error('Error fetching PDF:', error);
  });

```

3. 使用这个组件
```html
<template>
  <PdfViewer :url="url" />
</template>
```


<details>
  <summary>💌 Final Note</summary>
  <br />
  This project is dedicated to <strong>JunJun</strong>.
</details>
