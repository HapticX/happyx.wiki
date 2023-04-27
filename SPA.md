# Single Page Application

Basic Code of `main.nim`
```nim
import happyx

var app = registerApp()

app.routes:
  "/":
    buildHtml(hDiv):
      "Hello, world!"

app.start()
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
