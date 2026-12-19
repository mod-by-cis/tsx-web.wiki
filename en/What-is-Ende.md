[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Ende) · **English**

Ende is a variant (fork) of Deno from which **Node and npm have been removed**. Deno's way of working stays: TypeScript run directly, JSR and browser standards.

## How it differs from Deno

| | Deno | Ende |
| --- | --- | --- |
| `node:` modules | yes | no |
| `npm:` packages and `package.json` | yes | no |
| `node_modules` folder | may appear | never appears |
| `jsr:` packages and `https://` addresses | yes | yes |
| settings file | `deno.json` | `ende.json` or `deno.json` |

## What works unchanged

- Code with `Deno.…`. The name `Deno` stays in Ende for good and means the same as `Ende`.
- The `deno.json` file, if there is no `ende.json` next to it.
- `DENO_…` variables, with a warning that the new name is `ENDE_…`.

All of it: [Coming from Deno](https://docs.ende.sh/runtime/getting_started/coming_from_deno/).

## In 🌐️TSX-WEB

**State: in preparation.** The code is written for Ende too, but 🌐️TSX-WEB has not been run in it yet. We already know what will be needed:

1. In `ConfigTSXWEB.toml`: `loader = "loader without node"`. The other loader uses `node:` modules, which Ende does not have.
2. Libraries from [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh), not from `npm:`. Every project made by `init` already does this.
3. Commands begin with `ende`: `ende serve -A start.ts`.

Ende is closer to our goal than Deno. Once 🌐️TSX-WEB works here without Node and npm, it will also work in [our own runtime](https://github.com/mod-by-cis/tsx-web/wiki/Goal-2-independence-from-the-runtime).

## Installing

Windows:

```powershell
irm https://ende.sh/install.ps1 | iex
```

Linux and Mac:

```sh
curl -fsSL https://ende.sh/install.sh | sh
```

Ende and Deno can be installed side by side.

## Read on

- [The Ende site](https://ende.sh/) and [documentation](https://docs.ende.sh/)
- [A list of `Ende.…` functions](https://docs.ende.sh/api/ende/)
- [The code and releases](https://github.com/theende/ende)
