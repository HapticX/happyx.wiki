# Static Site Generation

Basic Code of `main.nim`
```nim
import happyx

serve("127.0.0.1", 5000):
  get "/":
    req.answer "Hello, world!"
```
Compilation
```bash
nim c -r -d:debug main
```