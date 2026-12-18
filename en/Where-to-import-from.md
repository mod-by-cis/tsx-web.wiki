[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować) · **English**

You take ready-made parts from the internet with `import`. There is no installing and no `node_modules` folder: Deno fetches a file once and keeps it in its cache.

## Kinds of addresses

| Address | From where | Server | Browser |
| --- | --- | --- | --- |
| `./card.tsx`, `@/web/…` | your project | yes | yes |
| `jsr:@std/toml` | [JSR](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JSR) | yes | no |
| `https://esm.sh/preact` | [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh) | yes | yes |
| `https://raw.githubusercontent.com/…` | [GitHub](https://github.com/mod-by-cis/tsx-web/wiki/What-is-githubusercontent) | yes | no |
| `npm:…` | npm | we do not use it | no |

`npm:` works in Deno, but [Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Ende) does not have it. esm.sh gives the same packages.

## The import map

You write long addresses once, in `deno.json`, and give them short names:

```json
"imports": {
	"@/": "./",
	"preact": "https://esm.sh/preact@11.2.0",
	"preact/": "https://esm.sh/preact@11.2.0/"
}
```

In the code you then write only the name:

```ts
import { h } from "preact";
import { useState } from "preact/hooks";
import Card from "@/web/elements/Card.element.tsx";
```

- a name **without a slash** is one exact thing
- a name **with a slash** at the end covers everything that follows: `preact/hooks`, `preact/jsx-runtime`

You write a new version in one place.

## Why give a version

`https://esm.sh/preact` means "the newest". Tomorrow it may be another version, and the site will behave differently. `@11.2.0` always gives the same.

In addition, Deno saves checksums of fetched files in `deno.lock`. When a file at the same address changes, Deno reports it.

## Libraries in the browser

A hydrated component can use only libraries from the `browser-imports` list in [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#browser-imports). They must have an `https://` address, because the browser does not know `jsr:`.

## Other places

- [jsDelivr](https://www.jsdelivr.com/) and [unpkg](https://unpkg.com/): files from npm, unprocessed. Not every package will work this directly.
- [deno.land/x](https://deno.land/x): an older collection of Deno modules. New packages go to JSR.

## Read on

- [The import map, MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap)
- [Modules and dependencies in Deno](https://docs.deno.com/runtime/fundamentals/modules/)
