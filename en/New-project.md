[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Nowy-projekt) · **English**

You make a new project with one command: `init`. It writes the files and you can start the site at once.

## What you need

- **Deno** version 2: <https://docs.deno.com/runtime/getting_started/installation/>
- **TypeScript 7**, because the default loader uses it: the VS Code extension or the `tsgo` program, see [VS Code editor](https://github.com/mod-by-cis/tsx-web/wiki/VS-Code-editor)

Node and npm are not needed.

## From the menu

```sh
deno run -A jsr:@cis/tsx-web --ui --lang en
```

- `deno run` runs a program.
- `-A` gives it all permissions. `init` has to read and write files.
- `jsr:@cis/tsx-web` is the package address in [JSR](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JSR).
- `--ui` opens a menu in the terminal. In it you choose a command, e.g. `init`, and then its options.
- `--lang en` is the language of the menu and messages. Without `--lang` the menu asks for the language first.

Straight to `init`, without choosing a command:

```sh
deno run -A jsr:@cis/tsx-web --ui --lang en init
```

After a new release of the package, add `--reload`. Deno then downloads the newest version instead of the one in its cache.

## With flags

```sh
deno run -A jsr:@cis/tsx-web init "My site" --repo my-site --page-lang en-GB
```

| Part | What it sets |
| --- | --- |
| `"My site"` | the name of the main page: `title` in `ConfigTSXWEB.toml` |
| `--repo <name>` | a new project folder; without this flag `init` writes in the current folder |
| `--page-lang <code>` | the site's `lang`, e.g. `pl`, `en-GB`; `en-GB` by default |
| `--no-tip-vscode` | no `.vscode/extensions.json` and `.vscode/settings.json` |
| `--no-types` | no [type definitions](https://github.com/mod-by-cis/tsx-web/wiki/Type-definitions) and no `tsconfig.json` |
| `--no-git` | no `git init` |
| `--no-git-attr` | no `.gitattributes` |
| `--no-git-ignore` | no `.gitignore` |
| `--no-git-hook-pre-commit` | no `.githooks/pre-commit` |
| `--keep-vendor` | copies of downloaded modules in `vendor/` (`"vendor": true` in `deno.jsonc`) |

The `--dry-run` flag only prints what `init` would do. Help for `init` alone: `deno run -A jsr:@cis/tsx-web init --help --lang en`.

`init` does not ask about code colouring ([Tec](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec)), formulae ([Tex](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex)) or three.js. Every project has them from the start.

## From disk

You can run the package from a folder on disk instead of JSR:

```sh
deno run -A ../tsx-web/mod.ts init "Test" --repo test
```

Then `init` adds a `links` field to `deno.jsonc` with the path to that folder. Deno takes the package from disk, not from JSR.

## What gets made

```
my-site/
  deno.jsonc               commands, short names and library addresses
  ConfigTSXWEB.toml        site settings
  start.ts                 the start file
  web/
    routes/index.tsx       the first page, address /
    assets/styles.css      styles for the whole site
  .vscode/extensions.json  recommended extensions
  .vscode/settings.json    formatting and TypeScript 7 in the editor
  tsconfig.json            for the editor, together with types/
  types/                   type definitions
  .gitattributes
  .gitignore               trash/, dist/, .deno/, node_modules/ and more
  .githooks/pre-commit     the pre-commit hook
  .git/                    git init, unless the folder is already in a repository
```

The files from `.vscode/` down can be turned off with flags. What else the engine recognises: [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files).

`init` also writes into `deno.jsonc` the `deno fmt` style its files are written in. So the hook does not reject them at the first commit. When the project is the main folder of the repository, `init` turns the hook on at once: `git config core.hooksPath .githooks`. The hook checks `deno fmt` and `deno lint` and forbids `npm:` and `node:`.

🌐️TSX-WEB itself is not in the project. The framework stays in the package, so you get a new version by changing the number in `deno.jsonc`.

## Starting

```sh
cd my-site
deno task dev
```

The server prints an address, usually `http://localhost:8000/`. Change the text in `web/routes/index.tsx`, save the file, and the page reloads by itself. Other commands: [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands).

## Adding to an existing project

Go into the project folder and run `init` without `--repo`. `init` **overwrites nothing**:

- files that already exist are left unchanged, and it says so: `= unchanged`
- it writes nothing into an existing `deno.json` or `deno.jsonc`; it only prints the missing lines for you to copy

## What is in `deno.jsonc`

- `tasks`: the `start`, `dev`, `ghpages` and `x` commands
- `imports`: where to take 🌐️TSX-WEB from, the short names `@u/`, `@h/`, `@p/`, `@c/`, Preact and extras; this is the [import map](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from)
- `compilerOptions`: how to read [TSX](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX)
- `fmt`: the `deno fmt` style

`deno task x` runs the package commands in this project's version, e.g. `deno task x doctor` or `deno task x --ui`.

## Example project

A ready project with a few pages is in the [tsx-web-demo-starter](https://github.com/mod-by-cis/tsx-web-demo-starter) repository. Its pages are described in [Example project (starter)](https://github.com/mod-by-cis/tsx-web/wiki/Example-project-starter). In the 🌐️TSX-WEB repository it is a submodule in `demos/starter/`: [Working on 🌐️TSX-WEB](https://github.com/mod-by-cis/tsx-web/wiki/Repository#example-project-demosstarter).

## Read on

- [First site, step by step](https://github.com/mod-by-cis/tsx-web/wiki/First-site)
- [Start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file)
- [Settings (ConfigTSXWEB)](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB)
- [What you can import](https://github.com/mod-by-cis/tsx-web/wiki/What-you-can-import)
