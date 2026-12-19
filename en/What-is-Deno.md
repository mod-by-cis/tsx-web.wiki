[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Deno) · **English**

Deno is a program that runs TypeScript and JavaScript **outside the browser**. In 🌐️TSX-WEB it is the runtime: it reads files, opens the port and executes the code of pages.

```sh
deno run file.ts
deno serve start.ts
```

## What it contains

| Command | What it does |
| --- | --- |
| `deno run` | runs a file |
| `deno serve` | runs a server |
| `deno task` | runs a command saved in `deno.json` |
| `deno fmt` | formats code |
| `deno lint` | looks for typical mistakes |
| `deno check` | checks types |
| `deno publish` | sends a package to JSR |

Everything is in one program file. You install no separate tools.

## In 🌐️TSX-WEB

Deno works already, and 🌐️TSX-WEB is developed in it. The commands of a project: [Commands](https://github.com/mod-by-cis/tsx-web/wiki/Commands). The full list of functions we use: [What we take from Deno and Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende).

## Permissions

By default a program in Deno **can do nothing**: neither read files nor connect to the network. You give consent when you start it:

| Flag | Consent to |
| --- | --- |
| `--allow-read` | reading files |
| `--allow-net` | the network |
| `--allow-env` | environment variables |
| `-A` | everything |

🌐️TSX-WEB uses `-A` today, because the engine reads the project, opens a port and fetches libraries. More: [permissions in Deno](https://docs.deno.com/runtime/fundamentals/security/).

## Deno and Node

Deno contains replacements for Node modules (`node:fs` and the like) so that npm packages work. 🌐️TSX-WEB avoids them on purpose. The only place they appear is the loader `"@deno/loader with node:fs"`. How to do without it: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#loader).

## Installing

Windows:

```powershell
irm https://deno.land/install.ps1 | iex
```

Linux and Mac:

```sh
curl -fsSL https://deno.land/install.sh | sh
```

Updating: `deno upgrade`. The version: `deno --version`.

## Read on

- [The Deno site](https://deno.com/) and [documentation](https://docs.deno.com/)
- [The `deno.json` file](https://docs.deno.com/runtime/fundamentals/configuration/)
- [A list of `Deno.…` functions](https://docs.deno.com/api/deno/)
- [The code of Deno](https://github.com/denoland/deno), written in Rust
