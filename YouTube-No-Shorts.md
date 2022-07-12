A simple userscript redirects you from shorts to original YouTube video UI.

from this:

![圖片](https://user-images.githubusercontent.com/60565355/178459755-401bd37a-26a7-4e1f-af40-8ea7ed7917c6.png)

to this:

![圖片](https://user-images.githubusercontent.com/60565355/178459918-b1b326ec-9883-4057-bceb-5086b610c24e.png)


Just one line:)
```js
window.location = document.URL.replace('shorts/', 'watch?v=');
```