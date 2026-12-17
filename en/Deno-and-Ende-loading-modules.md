[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-wczytywanie-modułów) · **English**

The least visible part, and the hardest to replace. Deno and Ende take a `.tsx` file and simply run it. Part of the list [What we take from Deno and Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende).

## What the runtime does when it loads a page

1. It reads `site/routes/index.tsx`.
2. It turns TSX into JavaScript.
3. It looks for imports and works out the real address of each.
4. It fetches missing files from JSR and esm.sh, then keeps them on disk.
5. It repeats this for every imported file.
6. It executes the finished JavaScript.

## What we take from this

| Ability | Example | When |
| --- | --- | --- |
| running `.ts` and `.tsx` directly | `start.ts`, pages, the engine | **site** |
| the import map from `deno.json` | `@cis/tsx-web`, `@/`, `preact` | **site** |
| `jsr:` addresses | the engine and its dependencies | **site** |
| `https://` addresses | Preact from esm.sh | **site** |
| importing from an address worked out in code | `await import( address )` for pages found in `site/routes/` | **site** |
| a file as text | `import css from "./page.css" with { type: "text" }` | **site** |
| a file as JSON | `with { type: "json" }`, the package version number | init |
| `import.meta.url` | where this file is from, where the project is | **site** |
| `import.meta.main` | whether the package was run as a command | init, register |
| the `links` field | the package from disk instead of JSR | working on TSX-WEB |
| `deno task` | the commands `czytaj`, `czytaj-pisz`, `ghpages` | convenience |

## Does WASI have this

**No.** WASI gives files, network and a clock, but it does not know what JavaScript is. These abilities have to be built. There are two parts:

- **finding modules**: read the import map, work out the address, fetch, remember. This is an ordinary program and can be written in Rust.
- **executing**: this needs a JavaScript engine.

Both are described in [What WASM must contain](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain).

## Where the rules come from

- [Import maps in the HTML standard](https://html.spec.whatwg.org/multipage/webappapis.html#import-maps)
- [Modules in ECMAScript](https://tc39.es/ecma262/#sec-modules)
- [Import as text: a TC39 proposal](https://github.com/tc39/proposal-import-text)
- [The JSR registry API](https://jsr.io/docs/api): how to fetch a package without Deno
- [Modules in Deno](https://docs.deno.com/runtime/fundamentals/modules/)
