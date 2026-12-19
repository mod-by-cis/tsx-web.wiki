[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Repozytorium) · **English**

The code of 🌐️TSX-WEB: <https://github.com/mod-by-cis/tsx-web>. This page is for people who want to develop **the framework itself**. You do not need the repository to make your own site; [New project](https://github.com/mod-by-cis/tsx-web/wiki/New-project) is enough.

## Getting it

```sh
git clone https://github.com/mod-by-cis/tsx-web.git
cd tsx-web
git config core.hooksPath .githooks
```

You run the last command once. It turns on the guard.

## The guard before a commit

Git runs the file `.githooks/pre-commit` by itself before it saves a commit. The guard checks two things:

1. `deno fmt --check`: whether the files are formatted evenly
2. `deno lint`: whether the code has typical mistakes

When something is wrong, no commit is made, and the message says what to do. `deno fmt` corrects the formatting.

Git deliberately does not turn on such files by itself, because cloning someone's repository would then run someone's program. That is why you confirm it once with `git config`. More: [Git Hooks](https://git-scm.com/docs/githooks).

To skip the guard in an exceptional case: `git commit --no-verify`.

## What is where

| Place | What it holds |
| --- | --- |
| `mod.ts` | the entry of the package: `start` and the commands |
| `core/` | the engine: only what a page cannot do without |
| `cli/` | using the engine: `init`, `list`, `stop`, testing, export |
| `elements/` | ready-made elements (new HTML tags), optional |
| `templates/` | files that `init` copies to a project |
| `types/` | [type definitions](https://github.com/mod-by-cis/tsx-web/wiki/Type-definitions) |
| `book/` | this documentation, a separate repository |

Folders are divided by **what a thing deals with**, not into browser and server.

### In `core/`

| Folder | What it deals with |
| --- | --- |
| `server/` | starts the server, serves images and fonts |
| `routes/` | navigation, anchors, `Title`, the 404 page |
| `page/` | the skeleton of a page, styles, hydration |
| `pipes/` | `Tec` and `Tex` |
| `loader/` | turns TypeScript and TSX into JavaScript |
| `config/` | reads `ConfigTSXWEB.toml` and `deno.json` |
| `paths/` | where the project is and where the package is |
| `preact/` | Preact supplied by the project |

### In `cli/`

| Folder | What it deals with |
| --- | --- |
| `init/` | creates a project |
| `dev/` | a free port and page reloading when testing |
| `servers/` | `list`, `stop` and the register of running servers |

`core/` takes nothing from `cli/` or `elements/`. `mod.ts` joins them.

## Documentation in `book/`

A GitHub wiki is a separate Git repository. You can keep it on disk next to the code:

```sh
git clone https://github.com/mod-by-cis/tsx-web.wiki.git book
```

The `book/` folder is in `.gitignore`, so the two repositories do not get in each other's way. VS Code shows them as two separate ones.

## Checking before you push

```sh
deno fmt --check
deno lint
deno check mod.ts
deno publish --dry-run
```

The last command checks the package the way JSR will, but publishes nothing.

## Trying it on a real project

You can see changes in the code in a project created from disk:

```sh
deno run -A mod.ts init ../trial
```

Its `deno.json` has `links`, so the project takes the package from your folder. Start the server again and you have the new version.

## Two files for Git

- **`.gitignore`**: what not to save, e.g. `dist/`. `deno fmt`, `deno lint` and `deno publish` read it too.
- **`.gitattributes`**: how to treat some files. GitHub folds the long files from `types/` in comparisons and leaves them out of the language statistics.

## Licence

The code is under the [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/) licence:

- you may use it anywhere, also in closed and paid sites
- your site stays yours; the licence does not cover it
- if you change **the files of 🌐️TSX-WEB** and pass them on, their new code must be under MPL-2.0 too

Questions and answers: [MPL 2.0 FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/).

## Read on

- [Publishing to JSR](https://github.com/mod-by-cis/tsx-web/wiki/Publishing-to-JSR)
- [Goals](https://github.com/mod-by-cis/tsx-web/wiki/Goals)
