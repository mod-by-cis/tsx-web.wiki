[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy) · **English**

`start.ts` is the only file that connects your project with TSX-WEB. `init` creates it.

```ts
import { start } from "@cis/tsx-web";
import * as preact from "preact";
import { renderToString } from "preact-render-to-string";

export default await start( import.meta.url, { preact, renderToString } );
```

## What happens here

1. `import.meta.url` is the address of this file. From it TSX-WEB knows where the project is.
2. `start` reads the settings, looks for pages in `site/routes/` and prepares the code of islands.
3. It returns a server. `export default` hands it to `deno serve`, which runs it.

## Why the project supplies Preact itself

A package on JSR may not fetch anything from `https://` addresses, and we take Preact from [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh). So the project fetches it and passes it to `start`.

This has a benefit: the site and the framework share **one copy** of Preact. With two copies, hooks and contexts would not work. You choose the Preact version yourself in `deno.json`.

## Add-ons

Code colouring and formulae are supplied here too:

```ts
import { start } from "@cis/tsx-web";
import hljs from "highlight.js/lib/common";
import katex from "katex";
import * as preact from "preact";
import { renderToString } from "preact-render-to-string";

export default await start( import.meta.url, { preact, renderToString, hljs, katex } );
```

- `hljs` is needed for [Tec](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec) with colours
- `katex` is needed for [Tex](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex)

When something is missing, the error says exactly what to add.

## Types

`@cis/tsx-web` also exports types: `Podane` (what `start` accepts), `Serwer` (what it returns), `PodanyPreact`, `PodanyHljs` and `PodanyKatex`. You do not need them day to day.

## Read on

- [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands)
- [`import.meta` on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import.meta)
- [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/)
