[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy) · **English**

`start.ts` is the only file that connects your project with 🌐️TSX-WEB. `init` creates it.

```ts
import { start } from "@cis/tsx-web";
import hljs from "highlight.js/lib/common";
import katex from "katex";
import * as preact from "preact";
import { renderToString } from "preact-render-to-string";

export default await start( import.meta.url, { preact, renderToString, hljs, katex } );
```

## What happens here

1. `import.meta.url` is the address of this file. From it 🌐️TSX-WEB knows where the project is.
2. `start` reads the settings, looks for pages in `web/routes/` and prepares the code of hydrated components.
3. It returns a server. `export default` hands it to `deno serve`, which runs it.

## Why the project supplies Preact itself

A package on JSR may not fetch anything from `https://` addresses, and we take Preact from [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh). So the project fetches it and passes it to `start`.

This has a benefit: the site and the framework share **one copy** of Preact. With two copies, hooks and contexts would not work. You choose the Preact version yourself in `deno.jsonc`.

## Four libraries

- `preact` and `renderToString` draw the pages
- `hljs` colours the code in [Tec](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec)
- `katex` draws the formulae in [Tex](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex)

`init` writes all of them. If you remove `hljs` or `katex` and a page uses it, the error says exactly what to add.

## Types

`@cis/tsx-web` also exports types: `Provided` (what `start` accepts), `Server` (what it returns), `ProvidedPreact`, `ProvidedHljs` and `ProvidedKatex`. You do not need them day to day.

## Read on

- [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands)
- [`import.meta` on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import.meta)
- [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/)
