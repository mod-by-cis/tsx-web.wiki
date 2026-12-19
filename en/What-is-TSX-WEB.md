[![JSDelivr](https://img.shields.io/badge/jsDelivr-CDN-E84D3D?logo=jsdelivr&logoColor=white)](https://cdn.jsdelivr.net/gh/mod-by-cis/tsx-web/)
[![JSR](https://img.shields.io/jsr/v/@cis/tsx-web?label=JSR&logo=jsr&logoColor=F7DF1E&color=083344)](https://jsr.io/@cis/tsx-web)
[![esm.sh JSR](https://img.shields.io/badge/esm.sh-JSR-083344)](https://esm.sh/jsr/@cis/tsx-web)
[![GitHub Release](https://img.shields.io/github/v/release/mod-by-cis/tsx-web?label=Release&logo=github&logoColor=white&color=2EA043)](https://github.com/mod-by-cis/tsx-web/releases/latest)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github&logoColor=white)](https://github.com/mod-by-cis/tsx-web)
[![esm.sh GitHub](https://img.shields.io/badge/esm.sh-GitHub-181717)](https://esm.sh/gh/mod-by-cis/tsx-web)

[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX-WEB) · **English**

**TSX-WEB is a framework for making websites in HTML, CSS, TypeScript and Preact, with no build step.**

Write, save the file, and see the page in your browser straight away.

## Who it is for

1. You want to present something: a project, documentation, an idea, a tool.
2. You choose HTML, CSS, TypeScript and Preact to do it.
3. You do not want to set up build tools. The site should work straight out of the box, so you choose TSX-WEB.
4. Last of all, you choose [what to run it on](#what-to-run-it-on).

## How it works

- **A folder is an address.** The file `web/routes/contact/index.tsx` is the page `/contact`.
- **No build step.** TSX-WEB itself turns TypeScript and TSX into what the browser understands.
- **Changes show at once.** In testing mode the page reloads when you save a file.
- **The framework lives in the package.** Your project holds only your site, its settings and a short start file.

You can also save the finished site as plain files, for example for GitHub Pages.

## What to run it on

| Environment | Status |
| --- | --- |
| Deno | works today |
| Ende | in preparation |
| TSX-WEB's own environment (WebAssembly) | the goal of the project, the future default |

## Where the name comes from

You write **TSX** files, and **web** stands for both the website and **Web**Assembly.
