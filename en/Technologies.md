[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Technologie) · **English**

A map of the technologies that make up a site in 🌐️TSX-WEB. Each has its own short page: what it is, what it is for and where to learn more.

## The way from a file to the screen

```
You write             Turned by              The browser gets
──────────────        ─────────────────      ────────────────
a page in TSX    →    Preact on server   →   HTML
*.hydration.tsx  →    the loader         →   JavaScript
CSS              →    nothing            →   CSS
Rust             →    the Rust compiler  →   WebAssembly
```

## What runs in the browser

A page in the browser consists of these four things:

| Technology | What it is responsible for |
| --- | --- |
| [HTML](https://github.com/mod-by-cis/tsx-web/wiki/What-is-HTML) | content and its structure |
| [CSS](https://github.com/mod-by-cis/tsx-web/wiki/What-is-CSS) | appearance |
| [JavaScript](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JavaScript) | behaviour |
| [WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WebAssembly) | fast computation, code from other languages |

## What you write in

| Technology | What for |
| --- | --- |
| HTML and CSS | the same as above; you write them directly |
| [TypeScript](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TypeScript) | JavaScript with types: errors show before you run anything |
| [TSX](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX) | tags similar to HTML inside TypeScript |
| [Preact](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Preact) | components, that is, your own tags |
| [Signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals) | values that refresh the screen by themselves |
| [Rust](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Rust) | the language WebAssembly is made from |

## What stands in between

| Technology | What it is responsible for |
| --- | --- |
| [Hono](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Hono) | sends a request for an address to the right page |
| [Deno](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Deno) | runs everything |
| [Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Ende) | runs everything, without Node and npm |
| [WASI](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI) | lets WebAssembly work outside the browser |

## Where to take ready-made parts from

| Place | What is there |
| --- | --- |
| [JSR](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JSR) | packages in TypeScript, 🌐️TSX-WEB among them |
| [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh) | packages from npm, ready to import without npm |
| [githubusercontent](https://github.com/mod-by-cis/tsx-web/wiki/What-is-githubusercontent) | single files from GitHub |

How to put it together in a project: [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from).

## Where to start

If you know none of these, a good order is: HTML, CSS, JavaScript, TypeScript, TSX, Preact. You will learn the rest when you need it.
