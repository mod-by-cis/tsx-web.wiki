[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia) · **English**

There are two kinds of commands. The first you run **in a project** with `deno task`. The second belong to the **package itself** and work from any folder.

## In a project

| Command | When | What it does |
| --- | --- | --- |
| `deno task dev` | you are writing the site | test server, reloads the page when you save a file |
| `deno task start` | you are showing the site | server at a fixed address |
| `deno task ghpages` | you are publishing files | saves the finished site in `dist/` |

### `dev`: for work

The server watches the whole project except `dist/`, `trash/` and `.git/`. After a change it restarts, and the open page reloads by itself.

Errors show on the page, not only in the terminal:

- an error at start (e.g. a wrong `guide.pos`): the server stays on and shows an error page with the message and the stack trace at every address; after you save a fix it comes back by itself
- an error while drawing a page: the same error page with the address instead of a bare "500"
- a hydration error in the browser: a red panel in the bottom right corner
- warnings from [`[dev] warn-only`](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#dev): a yellow bar at the top of the page

At the address `/__parts` there is a list of all parts the pages use: kind, file, pages, CSS and a preview from the `preview` export ([Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files)). This page exists only in `dev`.

When port 8000 is in use, it takes the next free one and says so. After you save a file it stays at the same address.

### `start`: a fixed address

The port is set in advance, 8000 by default. When it is in use, the server does **not** start and shows an error. That is intended: a site at a fixed address must not quietly move somewhere else.

Set another port in `deno.jsonc`:

```json
"start": "deno serve -A --port=80 start.ts"
```

More options: [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/).

### `ghpages`: plain files

Saves the whole site in the `dist/` folder as HTML, CSS and JavaScript. You can put that folder on [GitHub Pages](https://docs.github.com/en/pages) or any file server. Deno is no longer needed there.

- the old `dist/` is removed first
- `404.html` is created too
- hydrated components work, because their code is saved as JavaScript

A project site on GitHub Pages lives under a sub-address, e.g. `/my-project/`. Pass it in the `BASE` variable:

```powershell
$env:BASE = "/my-project/"; deno task ghpages
```

```sh
BASE=/my-project/ deno task ghpages
```

The first form is for PowerShell, the second for Linux and Mac.

## Package commands

The easiest way is the menu:

```sh
deno run -A jsr:@cis/tsx-web --ui --lang en
```

In a project, `deno task x --ui` does the same. `deno task x` runs the package in the version written in the project's `deno.jsonc`, or the version on disk when there is `links`.

### Global flags

| Flag | What it does |
| --- | --- |
| `--ui` | a menu in the terminal: choose a command and its options |
| `--lang <en\|pl>` | language of the menu and messages; without it English, and `--ui` asks first |
| `--dry-run` | only prints what the command would do |
| `-h`, `--help` | help for a command, or the full guide without a command |
| `-v`, `--version` | the version of the package used, its source (disk with `links`, or JSR) and, for disk, the commit |

### All commands

```sh
deno run -A jsr:@cis/tsx-web init "My site" --repo my-site
deno run -A jsr:@cis/tsx-web outdated
deno run -A jsr:@cis/tsx-web libs signals
deno run -A jsr:@cis/tsx-web new page koty/czarne
deno run -A jsr:@cis/tsx-web routes
deno run -A jsr:@cis/tsx-web doctor
deno run -A jsr:@cis/tsx-web fix-types
deno run -A jsr:@cis/tsx-web check-remap
deno run -A jsr:@cis/tsx-web fix-remap
deno run -A jsr:@cis/tsx-web list
deno run -A jsr:@cis/tsx-web stop 8001
deno run -A jsr:@cis/tsx-web stop all
```

From disk, give a path instead of `jsr:@cis/tsx-web`, e.g. `../tsx-web/mod.ts`.

- `init` creates a project: [New project](https://github.com/mod-by-cis/tsx-web/wiki/New-project).
- `outdated` (short: `old`) shows libraries that have a newer version.
- `libs` lists the libraries in the tsx-web set: what can be imported from them, with a description and a ready import line. With a word, e.g. `libs signals`, it shows only the matching ones.
- `new` creates a file with the right ending and a code skeleton: `new page cats/black`, `new hydration web/routes/cats/Counter`, `new element code/Card`, `new fragment code/Footer`, `new layout cats`, `new state cats`. An empty `.css` file is created next to it unless you add `--no-css`. It never overwrites existing files. See [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files).
- `routes`, run in the project folder, prints the page map: address, title (in brackets: the default from `ConfigTSXWEB.toml`), `guide`, the `_layout.tsx` frames and the `_state.ts` files that cover the page. It loads pages like the server, but opens no port.
- `doctor`, run in the project folder, does all checks without starting the server: project files, libraries compared with the list, pages (frames, `guide`, `_state.ts` scope), hydrated components (whether the loader turns them into JavaScript) orphan `.css` files and `types/` compared with the package. Each step gets `ok`, `uwaga` (warning) or `błąd` (error); with an error the exit code is 1.
- `fix-types` refreshes `types/` with the package type files: it creates missing ones, replaces different ones (the old version goes to `trash/types/`) and skips identical ones. Other files in `types/` are left alone.
- `check-remap` compares `deno.jsonc` with the tsx-web library list; it changes nothing.
- `fix-remap` adds and corrects the lines from the list in `deno.jsonc` and the names in `browser-imports`: [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from).
- `list` shows the running 🌐️TSX-WEB servers: port, kind, process number and folder.
- `stop 8001` stops the server on that port.
- `stop all` stops every 🌐️TSX-WEB server.
- `stop` alone stops nothing; it only shows the list.

### Newer versions of libraries

`outdated` reads `deno.jsonc` and asks esm.sh and JSR for the newest versions:

```
preact  11.2.0  → 11.3.0
katex   0.19.1  = up to date / aktualna
```

- it changes nothing; you write the version yourself
- give another folder at the end: `outdated project-name`
- in a folder without `deno.jsonc` it checks the versions that `init` writes to new projects

Deno has a similar command, [`deno outdated`](https://docs.deno.com/runtime/reference/cli/outdated/), but that one does not check `https://esm.sh` addresses.

### Why `stop` is safe

Every server signs itself into a register and holds a lock on its file. When the server ends, even suddenly, the system releases the lock by itself. `stop` touches only processes that hold a lock. It will not stop another program, even one that uses the given port.

The register is in the user's folder:

- Windows: `%LOCALAPPDATA%\tsx-web\processes`
- Linux and Mac: `~/.local/state/tsx-web/processes`

## Environment variables

| Variable | What for |
| --- | --- |
| `RELOAD=1` | turns on testing mode; set by `dev` |
| `BASE` | sub-address of the site in `ghpages` |
| `TSGO` | full path to TypeScript 7: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#loader) |
| `DENO_SERVE_ADDRESS` | the address from which `dev` looks for a free port, e.g. `tcp:0.0.0.0:9000` |

## Read on

- [`deno task`](https://docs.deno.com/runtime/reference/cli/task/): how the commands in `deno.jsonc` work
- [What is Deno](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Deno)
