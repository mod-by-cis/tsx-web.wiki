[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-esm-sh) · **English**

esm.sh is a server that gives packages from npm as **ready ES modules**. You import them by an ordinary address. You need neither Node, npm nor a build step.

```ts
import { h } from "https://esm.sh/preact@11.3.0";
```

It works the same on the server and in the browser. That is why 🌐️TSX-WEB takes Preact, highlight.js and KaTeX from here.

## How the address is built

```
https://esm.sh/preact@11.3.0/hooks
               ──┬─── ──┬─── ──┬──
              package version  part of the package
```

There are other sources besides npm:

| Source | Example |
| --- | --- |
| JSR | `https://esm.sh/jsr/@std/encoding@1.0.0/base64` |
| GitHub | `https://esm.sh/gh/microsoft/tslib@v2.8.0` |

Through `/jsr/` you can therefore use a JSR package also in the **browser**, where a plain `jsr:` address does not work.

## Additions after the question mark

| Addition | What it does |
| --- | --- |
| `?external=preact` | do not include Preact; take it from the site's import map |
| `?deps=preact@11.3.0` | use exactly this version of a dependency |
| `?alias=react:preact/compat` | give Preact instead of React |
| `?dev` | a version with descriptions of errors, for finding faults |
| `?target=es2022` | which browsers to prepare the code for |

More: [the description in the repository](https://github.com/esm-dev/esm.sh#readme).

## The most common trap: two Preacts

A library that uses Preact itself can bring **a second copy**. Hooks and signals then do not work, and the error is unclear. `?external=preact` helps:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact,@preact/signals-core"
```

## Libraries written for React

Many of them will work with Preact through the compatibility layer `preact/compat`:

```json
"some-library": "https://esm.sh/some-library@1.0.0?alias=react:preact/compat,react-dom:preact/compat&external=preact"
```

Not every one. You have to check. More: [preact/compat](https://preactjs.com/guide/v11/differences-to-react).

## When there is no internet

Deno remembers fetched files, so the server will start without the network. The browser fetches Preact from esm.sh, so the first time it needs a connection.

## Read on

- [The esm.sh site](https://esm.sh/)
- [The code](https://github.com/esm-dev/esm.sh)
- [Preact without a build step](https://preactjs.com/guide/v11/no-build-workflows)
