[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Repozytorium) · **English**

The code of 🌐️TSX-WEB: <https://github.com/mod-by-cis/tsx-web>. This page is for people who want to develop **the framework itself**. You do not need the repository to make your own site; [New project](https://github.com/mod-by-cis/tsx-web/wiki/New-project) is enough.

## Getting it

```sh
git clone --recurse-submodules https://github.com/mod-by-cis/tsx-web.git
cd tsx-web
git config core.hooksPath .githooks
```

`--recurse-submodules` also downloads the [example project](#example-project-demosstarter). You run the last command once. It turns on the guard.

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
| `mod.ts` | the package entry: joins `core/`, `infra/deno/`, `elements/` and `controls/`, exports `start` and runs the commands |
| `core/` | the engine, independent of `Deno.*` |
| `infra/` | runtimes: `deno/` works, `ende/` and `rust/` are empty for now |
| `elements/` | ready-made elements in two groups: `universal/` and `hydration/` |
| `controls/` | 2D (`d2/`) and 3D (`d3/`) [view controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls) |
| `mapping/` | the list of libraries from esm.sh: version, `imports` lines, entry points |
| `templates/` | files copied by `init` and `new`; `templates/types/` goes into projects as `types/` |
| `types/` | [type definitions](https://github.com/mod-by-cis/tsx-web/wiki/Type-definitions) for the editor in the repository itself |
| `demos/` | example projects as Git submodules |
| `scripts/` | working and release scripts |
| `tests/` | tests |
| `trash/` | set-aside files; Git, `deno fmt` and `deno lint` skip them |
| `.github/` | GitHub Actions: publishing to JSR and the `dist` branch |

`demos/`, `scripts/`, `.github/`, `.githooks/`, `.vscode/` and the working files `CLAUDE.md`, `roadmap.md`, `todo.md`, `next.txt` do not go to JSR (the `publish.exclude` field in `deno.jsonc`).

The folders are split by **what something deals with**, not into browser and server.

### In `core/`

| Folder | What it deals with |
| --- | --- |
| `server/` | starts the server, loads the pages, serves images, fonts and styles |
| `routes/` | navigation, anchors, `_layout.tsx` frames, `_state.ts` state, the 404 page, `/__parts` |
| `page/` | the page skeleton, styles, theme, hydration, state |
| `pipes/` | `Tec` and `Tex` |
| `config/` | reads `ConfigTSXWEB.toml` and `deno.jsonc`, compares libraries with the list |
| `paths/` | where the project is and where the package is; file access |
| `preact/` | the Preact given by the project |

### In `infra/deno/`

| Folder | What it deals with |
| --- | --- |
| `core/` | the command parser, guides and the terminal menu (`--ui`) |
| `config/` | the list of commands, flags and messages in two languages |
| `jobs/` | the commands themselves: `init`, `new`, `routes`, `doctor`, `libs`, `outdated`, `fix-types`, `check-remap`, `fix-remap`, `list`, `stop`, the export to `dist/` |
| `syntax/` | loaders: turning TypeScript and TSX into JavaScript |

`core/` takes nothing from `elements/` or from the commands in `infra/deno/`. `mod.ts` joins them.

## Example project: `demos/starter`

`demos/starter/` is a Git submodule: the separate repository [tsx-web-demo-starter](https://github.com/mod-by-cis/tsx-web-demo-starter), branch `main`. The list of submodules is in `.gitmodules`. The starter's pages: [Example project (starter)](https://github.com/mod-by-cis/tsx-web/wiki/Example-project-starter).

Its `deno.jsonc` has `"links": ["../.."]`, so it uses the package from the 🌐️TSX-WEB repository, not from JSR. Changes in the package show in it at once.

A change in the starter takes two commits:

1. in `demos/starter/`: a commit and `git push`
2. in the main repository: `git add demos/starter` and a commit; this commit saves the pointer to the starter's commit

A repository cloned without `--recurse-submodules` gets the starter with `git submodule update --init`.

## Documentation

The GitHub wiki is a separate Git repository:

```sh
git clone https://github.com/mod-by-cis/tsx-web.wiki.git
```

## The `dist` branch

The `dist` branch shares no history with `main`. The results of some scripts go there, e.g. bundled files, so they do not clutter the main branch. The address `https://esm.sh/gh/mod-by-cis/tsx-web@dist` uses it.

## Checking before sending

```sh
deno fmt --check
deno lint
deno check mod.ts
deno publish --dry-run
```

The last command checks the package the way JSR will, but publishes nothing.

## Trying it on a real project

You see changes in the code in the starter or in a project made from disk:

```sh
deno run -A mod.ts init "Test" --repo ../test
```

Its `deno.jsonc` has `links`, so the project takes the package from your folder. Start the server again and you have the new version. `deno task x -v` shows where the project took the package from.

## Two files for Git

- **`.gitignore`**: what not to save, e.g. `dist/` and `trash/`. `deno fmt`, `deno lint` and `deno publish` read it too.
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
