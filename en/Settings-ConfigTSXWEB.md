[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB) · **English**

`ConfigTSXWEB.toml` is the file with the site settings. It sits in the main project folder, next to `start.ts`. Every key is optional.

```toml
#:schema ./types/ConfigTSXWEB.schema.json
lang = "en-GB"
title = "My site"
browser-imports = [ "preact", "preact/" ]
loader = "loader without node"
GuideBarAxis = "Row"
StickyHeadings = true
```

The file format is [TOML](https://toml.io/en/). A `#` starts a comment. The first line points to the schema in `types/`. An editor with the Even Better TOML extension then suggests the keys, shows their descriptions and checks the values.

## All keys

| Key | Value | Default |
| --- | --- | --- |
| `lang` | a string | `"pl"` |
| `title` | a string | `"tsx-web"` |
| `browser-imports` | a list of strings | `[ "preact", "preact/" ]` |
| `loader` | one of two names | `"loader without node"` |
| `CssDisabledNormalize` | `true` or `false` | `false` |
| `CssDisabledHardReset` | `true` or `false` | `false` |
| `GuideBarAxis` | `"Row"` or `"Col"` | `"Row"` |
| `GuideBarColPinned` | `true` or `false` | `false` |
| `StickyHeadings` | `true` or `false` | `true` |
| `[dev]` `warn-only` | a list of check names | `[]` |
| `[dev]` `loader` | one of two names | none |

Without the file all defaults apply. `init` writes all keys into the file, with comments. **A typo in a key name stops the server** and shows the list of allowed names. So a wrong setting is never silently skipped.

## `lang`

Goes into `<html lang="…">`. Screen readers, search engines, translators and the browser use it, for example to hyphenate words. Codes: [the `lang` attribute on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang).

## `title`

The title on the browser tab for every page that has no title of its own. You give a page its own title in its file:

```tsx
export const title = "Contact";
```

## `browser-imports`

The libraries that [hydrated components](https://github.com/mod-by-cis/tsx-web/wiki/Hydration), the code running in the browser, may use. Every name on the list must be in `imports` in `deno.jsonc` and point to an `https://` address. The browser does not understand `jsr:` or `npm:` addresses.

`init` writes by itself the libraries from the tsx-web set that work in the browser: Preact, [signals](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals) and three.js, each also under a second name with the `@cis/tsx-web/remap/` prefix. In `deno.jsonc`:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact,@preact/signals-core",
"@preact/signals/utils": "https://esm.sh/@preact/signals@2.12.0/utils?external=preact,@preact/signals-core,@preact/signals",
"@preact/signals-core": "https://esm.sh/@preact/signals-core@1.15.0",
"three": "https://esm.sh/three@0.188.0",
"three/": "https://esm.sh/three@0.188.0/"
```

In `ConfigTSXWEB.toml`:

```toml
browser-imports = [ "preact", "preact/", "@preact/signals", "@preact/signals/utils", "@preact/signals-core", "three", "three/" ]
```

The `?external=` suffix makes signals use the same Preact as the page: [What is esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh).

You do not have to add `highlight.js/`. 🌐️TSX-WEB adds it by itself when a hydrated component uses Tec.

## `loader`

The browser knows neither TypeScript nor TSX. The loader turns them into JavaScript on the fly.

| Name | Pros | Needs |
| --- | --- | --- |
| `"loader without node"` | not a single `node:` module; works in Deno and in Ende | TypeScript 7.1 or newer |
| `"@deno/loader with node:fs"` | does not need TypeScript 7 | the `node:` modules built into Deno; does not work in Ende |

The loader without Node is the default. It looks for TypeScript 7 in this order:

1. in the `TSGO` variable: the full path to `tsc` or `tsgo`
2. in a `ts7` folder
3. in the [VS Code extension](https://github.com/mod-by-cis/tsx-web/wiki/VS-Code-editor), the newest installed version
4. as `tsc` or `tsgo` in `PATH`

Setting `TSGO` permanently on Windows:

```powershell
[Environment]::SetEnvironmentVariable( "TSGO", "C:\path\tsc.exe", "User" )
```

In the end, our own loader in WebAssembly will replace both: [Goal 1: our own loader](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader).

## CSS: reset

The weakest CSS layer, `reset`, has two files from the engine. You turn off each one separately:

| Key | `true` turns off |
| --- | --- |
| `CssDisabledNormalize` | `normalize.css`: evening out differences between browsers |
| `CssDisabledHardReset` | `reset.css`: zeroing all browser styles |

The order of layers: [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files#who-wins-in-css).

## `GuideBarAxis` and `GuideBarColPinned`

The navigation layout:

- `"Row"`: bars at the top of the page
- `"Col"`: a column on the left, opened with a button in the top right corner, next to the theme switch

With `"Col"`, `GuideBarColPinned = true` pins the column at start: it then stands next to the content all the time. The pin in the column switches this in the browser and remembers the choice. See [Navigation](https://github.com/mod-by-cis/tsx-web/wiki/Navigation-RoutesGuide#bars-or-a-column).

## `StickyHeadings`

With `true`, the headings of [`Section`](https://github.com/mod-by-cis/tsx-web/wiki/Section-element) stay at the top while scrolling, as long as their section lasts. The `stickyDisabled` attribute turns it off for one section.

## `[dev]`

This section works only in `deno task dev`. It must stand at the end of the file, after the plain keys.

### `warn-only`

Turns chosen errors into warnings, so they do not stop you while you write a page:

```toml
[dev]
warn-only = [ "guide", "state-scope" ]
```

| Value | Error | What happens instead |
| --- | --- | --- |
| `"guide"` | a wrong position or number in `guide`, the same position on two pages | the page is not in the navigation |
| `"state-scope"` | a `_state.ts` from outside the page's branch | the page uses it |
| `"libraries"` | a library address different from the tsx-web list | a warning remains |

Every such warning goes to the terminal and to a yellow bar at the top of every page. `start`, `ghpages` and `doctor` still stop on these errors. Errors that make a page impossible to draw cannot be turned off.

### `loader`

A temporary loader for `dev` only, for tests:

```toml
[dev]
loader = "@deno/loader with node:fs"
```

`@deno/loader` uses the `node:` modules built into Deno and does not work in Ende.

## Read on

- [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands)
- [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from)
