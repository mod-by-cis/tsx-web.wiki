[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia) · **English**

There are two kinds of commands. The first you run **in a project** with `deno task`. The second belong to the **package itself** and work from any folder.

## In a project

| Command | When | What it does |
| --- | --- | --- |
| `deno task czytaj-pisz` | you are writing the site | test server, reloads the page when you save a file |
| `deno task czytaj` | you are showing the site | server at a fixed address |
| `deno task ghpages` | you are publishing files | saves the finished site in `dist/` |

The names are Polish: `czytaj` means "read", `czytaj-pisz` means "read and write".

### `czytaj-pisz`: for work

The server watches the whole project except `dist/`, `__to_delete/` and `.git/`. After a change it restarts, and the open page reloads by itself.

When port 8000 is in use, it takes the next free one and says so. After you save a file it stays at the same address.

### `czytaj`: a fixed address

The port is set in advance, 8000 by default. When it is in use, the server does **not** start and shows an error. That is intended: a site at a fixed address must not quietly move somewhere else.

Set another port in `deno.json`:

```json
"czytaj": "deno serve -A --port=80 start.ts"
```

More options: [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/).

### `ghpages`: plain files

Saves the whole site in the `dist/` folder as HTML, CSS and JavaScript. You can put that folder on [GitHub Pages](https://docs.github.com/en/pages) or any file server. Deno is no longer needed there.

- the old `dist/` is removed first
- `404.html` is created too
- hydrated components work, because their code is saved as JavaScript

A project site on GitHub Pages lives under a sub-address, e.g. `/my-project/`. Pass it in the `BAZA` variable:

```powershell
$env:BAZA = "/my-project/"; deno task ghpages
```

```sh
BAZA=/my-project/ deno task ghpages
```

The first form is for PowerShell, the second for Linux and Mac.

## Package commands

```sh
deno run -A jsr:@cis/tsx-web init project-name
deno run -A jsr:@cis/tsx-web outdated
deno run -A jsr:@cis/tsx-web list
deno run -A jsr:@cis/tsx-web stop 8001
deno run -A jsr:@cis/tsx-web stop all
```

From disk, give a path instead of `jsr:@cis/tsx-web`, e.g. `../tsx-web/mod.ts`.

- `init` creates a project: [New project](https://github.com/mod-by-cis/tsx-web/wiki/New-project).
- `outdated` shows libraries that have a newer version.
- `list` shows the running TSX-WEB servers: port, kind, process number and folder.
- `stop 8001` stops the server on that port.
- `stop all` stops every TSX-WEB server.
- `stop` alone stops nothing; it only shows the list.

### Newer versions of libraries

`outdated` reads `deno.json` and asks esm.sh and JSR for the newest versions:

```
preact  11.2.0  → 11.3.0
katex   0.19.1  = up to date / aktualna
```

- it changes nothing; you write the version yourself
- give another folder at the end: `outdated project-name`
- in a folder without `deno.json` it checks the versions that `init` writes to new projects

Deno has a similar command, [`deno outdated`](https://docs.deno.com/runtime/reference/cli/outdated/), but that one does not check `https://esm.sh` addresses.

### Why `stop` is safe

Every server signs itself into a register and holds a lock on its file. When the server ends, even suddenly, the system releases the lock by itself. `stop` touches only processes that hold a lock. It will not stop another program, even one that uses the given port.

The register is in the user's folder:

- Windows: `%LOCALAPPDATA%\tsx-web\processes`
- Linux and Mac: `~/.local/state/tsx-web/processes`

## Environment variables

| Variable | What for |
| --- | --- |
| `PRZELADUJ=1` | turns on testing mode; set by `czytaj-pisz` |
| `BAZA` | sub-address of the site in `ghpages` |
| `TSGO` | full path to TypeScript 7: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#loader) |
| `DENO_SERVE_ADDRESS` | the address from which `czytaj-pisz` looks for a free port, e.g. `tcp:0.0.0.0:9000` |

## Read on

- [`deno task`](https://docs.deno.com/runtime/reference/cli/task/): how the commands in `deno.json` work
- [What is Deno](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Deno)
