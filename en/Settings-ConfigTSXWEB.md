[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB) · **English**

`ConfigTSXWEB.toml` holds the settings of a site. It lives in the main folder of the project, next to `start.ts`. It has four keys, and every one is optional.

```toml
jezyk = "en-GB"
tytul = "My site"
przegladarka = [ "preact", "preact/" ]
loader = "loader without node"
```

The file format is [TOML](https://toml.io/en/). The `#` sign starts a comment.

The key names are Polish: `jezyk` is "language", `tytul` is "title", `przegladarka` is "browser".

## All keys

| Key | Value | Default |
| --- | --- | --- |
| `jezyk` | text | `"pl"` |
| `tytul` | text | `"tsx-web"` |
| `przegladarka` | list of texts | `[ "preact", "preact/" ]` |
| `loader` | one of two names | `"@deno/loader with node:fs"` |

Without the file, all defaults apply. **A typo in a key name stops the server** and shows the list of allowed names. A wrong setting is therefore never skipped quietly.

## `jezyk`

Goes into `<html lang="…">`. Screen readers, search engines, translators and the browser use it, for example when hyphenating words. Codes: [the `lang` attribute on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang).

## `tytul`

The title on the browser tab for every page without its own. A page sets its own title in its file:

```tsx
export const tytul = "Contact";
```

## `przegladarka`

The libraries that [islands](https://github.com/mod-by-cis/tsx-web/wiki/Islands), the code running in the browser, may use. Every name on the list must be in `imports` in `deno.json` and point to an `https://` address. The browser does not understand `jsr:` or `npm:` addresses.

Example: [signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals) in islands.

In `deno.json`:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact"
```

In `ConfigTSXWEB.toml`:

```toml
przegladarka = [ "preact", "preact/", "@preact/signals" ]
```

The ending `?external=preact` makes signals use the same Preact as the site: [What is esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh).

You do not have to add `highlight.js/`. TSX-WEB adds it by itself when an island uses Tec.

## `loader`

The browser knows neither TypeScript nor TSX. The loader turns them into JavaScript on the fly. There are two to choose from:

| Name | Advantage | Needs |
| --- | --- | --- |
| `"@deno/loader with node:fs"` | works straight away | the `node:` modules built into Deno |
| `"loader without node"` | not a single `node:` module | TypeScript 7 |

The loader without Node looks for TypeScript 7 in this order:

1. in the `TSGO` variable: the full path to `tsc` or `tsgo`
2. in the [VS Code extension](https://github.com/mod-by-cis/tsx-web/wiki/VS-Code-editor), the newest installed version
3. as `tsgo` in `PATH`

Setting `TSGO` permanently on Windows:

```powershell
[Environment]::SetEnvironmentVariable( "TSGO", "C:\path\tsc.exe", "User" )
```

In the end, our own loader in WebAssembly will replace both: [Goal 1: our own loader](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader).

## Read on

- [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands)
- [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from)
