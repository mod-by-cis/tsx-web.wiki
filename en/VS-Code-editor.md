[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Edytor-VS-Code) · **English**

🌐️TSX-WEB works with any editor. This page shows how to set up **VS Code** so that it gives hints and finds errors before you open the page.

## The TypeScript 7 extension

<https://marketplace.visualstudio.com/items?itemName=TypeScriptTeam.native-preview>

It is published by Microsoft and free. It contains **native TypeScript 7**: an ordinary program, not a script for Node. 🌐️TSX-WEB uses it for two things:

1. **The editor.** Hints, go to definition and the error list work faster.
2. **The loader without Node.** 🌐️TSX-WEB uses the same program to turn TypeScript into JavaScript. It finds it by itself; there is nothing to set.

### Installing

`init` creates `.vscode/extensions.json` (unless you pass `--no-tip-vscode`). VS Code then offers the recommended extensions when you open the project: TypeScript 7, Deno and Even Better TOML. You can also use the link above.

Next to it comes `.vscode/settings.json`: formatting with `deno fmt` on save, the schema for `ConfigTSXWEB.toml`, and TypeScript 7 turned on in the editor.

### Turning it on in the editor

Open the command palette (`Ctrl+Shift+P`) and choose `TypeScript: Enable TypeScript 7`. This setting does the same:

```json
"js/ts.experimental.useTsgo": true
```

This concerns only the editor. The loader works without it, as long as the extension is installed.

### Where the program is

```
%USERPROFILE%\.vscode\extensions\typescriptteam.native-preview-…\
  node_modules\@typescript\typescript-win32-x64\lib\tsc.exe
```

There is a `node_modules` folder in the path, but that is only a name. `tsc.exe` does not need Node.

## The Deno extension

<https://marketplace.visualstudio.com/items?itemName=denoland.vscode-deno>

It knows `deno.jsonc`, so it understands imports from `jsr:`, `https://` addresses and short names such as `@cis/tsx-web`. TypeScript alone does not read `deno.jsonc` in the editor and may underline such an import in red even though the site works.

## `tsconfig.json` and `types/`

`init` adds them by itself unless you pass `--no-types`. They are only for the editor:

- `tsconfig.json` tells TypeScript how to read TSX
- `types/` holds the [type definitions](https://github.com/mod-by-cis/tsx-web/wiki/Type-definitions), with descriptions in Polish

The server does not use them. Deno reads only `deno.jsonc`.

## Read on

- [What is TypeScript](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TypeScript)
- [Settings: loader](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#loader)
- [The Deno extension: documentation](https://docs.deno.com/runtime/reference/vscode/)
