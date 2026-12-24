<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">term</h1>

<p align="center">
  Terminal boot mark and timestamped status lines for <a href="https://github.com/uranest/ura">ura</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
  <img src="https://img.shields.io/badge/deps-core%20cstd-555" alt="deps core cstd">
</p>

---

Draw a short boot mark, then one timestamped line per event. Colour comes from `@/core` `io` and turns on when the stream is a terminal. A TTY also plays the boot draw-in.

```ura
use "@/core"
use "@/term"

fn main():
    term::banner("backend", "HTTP API")
    term::ok("listen  http://127.0.0.1:8080")
    term::kv("store", "127.0.0.1:5432")
    term::info("watching .ura files")
    term::hit(200, "GET", "/health", 0)
```

## API

| Call | Result |
|---|---|
| `term::banner(title, sub)` | compact `u r a` mark, then the title |
| `term::ok(text)` / `info` / `warn` / `fail` | `[ok]` `[info]` `[warn]` `[error]` with a clock |
| `term::kv(key, value)` | `[info]` line with a lane and a value |
| `term::hit(code, method, path, ms)` | HTTP request line |

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

- [http](https://github.com/uranest/http) — listen lines and request hits.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
