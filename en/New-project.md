[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Nowy-projekt) · **English**

One command creates a new project. `init` asks ten questions, writes the files, and you can run the site at once.

## What you need

- **Deno** version 2: <https://docs.deno.com/runtime/getting_started/installation/>
- optionally **VS Code** and the TypeScript 7 extension: [VS Code editor](https://github.com/mod-by-cis/tsx-web/wiki/VS-Code-editor)

Node and npm are not needed.

## The command

```sh
deno run -A --reload jsr:@cis/tsx-web@0.1.0-rc.1 init project-name
```

- `deno run` runs a program.
- `-A` grants it all permissions. `init` has to read and write files.
- `--reload` fetches the newest version instead of the cached one.
- `jsr:@cis/tsx-web` is the address of the package on [JSR](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JSR).
- `project-name` is the name of the new folder.

Until the package is on JSR, run `init` from disk:

```sh
deno run -A tsx-web/mod.ts init project-name
```

`init` then adds a `links` field to `deno.json` with the path to that folder. Deno takes the package from disk, not from JSR.

## Ten questions

Every question is in English and in Polish. `Enter` picks the default. The letter `t` means `[t]rue` and `[t]ak`, the letter `n` means `[n]o` and `[n]ie`. `y` for `yes` works too.

| Question | What it sets |
| --- | --- |
| Page title | `title` in `ConfigTSXWEB.toml`; the folder name by default |
| Page language code | `lang`, e.g. `pl`, `en-GB` |
| Run entirely without Node and npm? | "yes" by default: a `loader` without Node (see [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#loader)) and `"nodeModulesDir": "none"` in `deno.json` |
| Add `.vscode/extensions.json`? | recommends the TypeScript 7 extension; "yes" by default when running without Node |
| Add `types/`? | [type definitions](https://github.com/mod-by-cis/tsx-web/wiki/Type-definitions) and `tsconfig.json` for the editor |
| Initialise a Git repository? | "yes" by default: `git init`, unless the folder is already in a repository |
| Add `.gitattributes`? | "yes" by default: files made by programs and the line endings of the hook |
| Add `.gitignore`? | "yes" by default: `dist/`, `__to_delete/`, Deno working files, `node_modules/` |
| Add `.githooks/`? | "yes" by default: a check before each commit: `deno fmt`, `deno lint`, and without Node also no `npm:` or `node:` |
| Keep copies of modules in `vendor/`? | "no" by default: `"vendor": true` in `deno.json` |

`init` also writes into `deno.json` the `deno fmt` style its files are written in. So the hook does not reject them at the first commit. When the project is the main folder of the repository, `init` turns the hook on at once: `git config core.hooksPath .githooks`.

`init` does not ask about code colouring ([Tec](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec)) and formulae ([Tex](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex)). Every project has them from the start.

Without a terminal, for example in automation, `init` asks nothing and takes the defaults.

## What is created

```
project-name/
  deno.json                commands and library addresses
  ConfigTSXWEB.toml        site settings
  start.ts                 start file
  web/
    routes/index.tsx       first page, address /
    assets/styles.css      styles for the whole site
  .vscode/extensions.json  if chosen
  tsconfig.json            if types/ was chosen
  types/                   if chosen
  .gitattributes           if chosen
  .gitignore               if chosen
  .githooks/pre-commit     if chosen
  .git/                    if git init was chosen
```

What else the engine recognises: [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files).

TSX-WEB itself is not in the project. The framework stays in the package, so you get a new version by changing one number in `deno.json`.

## Running it

```sh
cd project-name
deno task dev
```

The server prints the address, usually `http://localhost:8000/`. Change some text in `web/routes/index.tsx`, save the file, and the page reloads by itself. The other commands: [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands).

## Adding it to an existing project

Go to the project folder and run `init` without a name:

```sh
deno run -A --reload jsr:@cis/tsx-web@0.1.0-rc.1 init
```

`init` **overwrites nothing**:

- files that already exist are left alone, and it says so: `= unchanged / już jest, bez zmian`
- it does not write to an existing `deno.json`; it only prints the missing lines for you to copy

## What is in `deno.json`

- `tasks`: the commands `start`, `dev` and `ghpages`
- `imports`: where TSX-WEB, Preact and the add-ons come from; this is the [import map](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from)
- `compilerOptions`: how to read [TSX](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX)

## Read on

- [First site, step by step](https://github.com/mod-by-cis/tsx-web/wiki/First-site)
- [Start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file)
- [Settings ConfigTSXWEB](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB)
- [What you can import](https://github.com/mod-by-cis/tsx-web/wiki/What-you-can-import)
