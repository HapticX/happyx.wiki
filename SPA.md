# Single Page Application

Basic Code of `main.nim`
```nim
import happyx

appRoutes("app"):  # "app" is id of application root element in HTML
  "/":
    buildHtml(hDiv):
      "Hello, world!"
```

Basic Code of `main.html`
```html
...
<body>
  <div id="app"></div>
  <script src="main.js"></script>
</body>
...
```

Compilation
```bash
nim js main
```
