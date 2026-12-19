[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB) · **English**

`ConfigTSXWEB.toml` holds the settings of a site. It lives in the main folder of the project, next to `start.ts`. It has four keys and a `[dev]` section, and every one of them is optional.

```toml
lang = "en-GB"
title = "My site"
browser-imports = [ "preact", "preact/" ]
loader = "loader without node"
```

The file format is [TOML](https://toml.io/en/). The `#` sign starts a comment.

## All keys

| Key | Value | Default |
| --- | --- | --- |
| `lang` | text | `"pl"` |
| `title` | text | `"tsx-web"` |
| `browser-imports` | list of texts | `[ "preact", "preact/" ]` |
| `loader` | one of two names | `"@deno/loader with node:fs"` |
| `[dev]` `warn-only` | a list of check names | `[]` |

Without the file, all defaults apply. **A typo in a key name stops the server** and shows the list of allowed names. A wrong setting is therefore never skipped quietly.

## `lang`

Goes into `<html lang="…">`. Screen readers, search engines, translators and the browser use it, for example when hyphenating words. Codes: [the `lang` attribute on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang).

## `title`

The title on the browser tab for every page without its own. A page sets its own title in its file:

```tsx
export const title = "Contact";
```

The name `title` is Polish for "title".

## `browser-imports`

The libraries that [hydrated components](https://github.com/mod-by-cis/tsx-web/wiki/Hydration), the code running in the browser, may use. Every name on the list must be in `imports` in `deno.json` and point to an `https://` address. The browser does not understand `jsr:` or `npm:` addresses.

Example: [signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals) in hydrated components.

`init` writes them by itself. In `deno.json`:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact,@preact/signals-core",
"@preact/signals/utils": "https://esm.sh/@preact/signals@2.12.0/utils?external=preact,@preact/signals-core,@preact/signals",
"@preact/signals-core": "https://esm.sh/@preact/signals-core@1.15.0"
```

In `ConfigTSXWEB.toml`:

```toml
browser-imports = [ "preact", "preact/", "@preact/signals", "@preact/signals/utils", "@preact/signals-core" ]
```

The ending `?external=` makes signals use the same Preact as the site: [What is esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh).

You do not have to add `highlight.js/`. 🌐️TSX-WEB adds it by itself when a hydrated component uses Tec.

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

## `[dev]`

A section for `deno task dev`. It turns chosen errors into warnings, so they do not stop you while you write a page:

```toml
[dev]
warn-only = [ "guide", "state-scope" ]
```

| Value | Error | What happens instead |
| --- | --- | --- |
| `"guide"` | a wrong position or number in `guide`, the same position on two pages | the page is not in the navigation |
| `"state-scope"` | a `_state.ts` from outside the page's branch | the page uses it |
| `"libraries"` | a library address different from the tsx-web list | a warning remains |

Every such warning goes to the terminal and to a yellow bar at the top of every page. `start`, `ghpages` and `doctor` still stop on these errors. Errors that make a page impossible to draw cannot be turned off. The section must stand at the end of the file, after the plain keys.

## Read on

- [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands)
- [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from)
