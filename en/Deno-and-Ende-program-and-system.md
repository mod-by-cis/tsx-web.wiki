[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-program-i-system) · **English**

What TSX-WEB wants to know about itself and the computer, and which programs it runs. Part of the list [What we take from Deno and Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende).

## Start and settings

| Function | What for | When | In WASI |
| --- | --- | --- | --- |
| `args` ([Deno](https://docs.deno.com/api/deno/~/Deno.args), [Ende](https://docs.ende.sh/api/ende/~/Ende.args)) | the commands `init`, `list`, `stop`, `ghpages` | **site** | `get-arguments` |
| `env.get` (`env` ([Deno](https://docs.deno.com/api/deno/~/Deno.env), [Ende](https://docs.ende.sh/api/ende/~/Ende.env))) | variables, e.g. `PRZELADUJ` and `BAZA` | **site** | `get-environment` |
| `env.set` (`env` ([Deno](https://docs.deno.com/api/deno/~/Deno.env), [Ende](https://docs.ende.sh/api/ende/~/Ende.env))) | passing a free port to `deno serve` | testing | none |
| `cwd` ([Deno](https://docs.deno.com/api/deno/~/Deno.cwd), [Ende](https://docs.ende.sh/api/ende/~/Ende.cwd)) | the folder in which the command was run | init, register | `get-initial-cwd` |
| `exit` ([Deno](https://docs.deno.com/api/deno/~/Deno.exit), [Ende](https://docs.ende.sh/api/ende/~/Ende.exit)) | ending the program with code 0 or 1 | export, init, register | `exit-with-code` |
| [`prompt`](https://docs.deno.com/api/web/~/prompt) | questions in `init` | init | `stdin` and `stdout` |

`env.set` is a way of talking to `deno serve`, which opens the port itself. Our own runtime will open the port by itself, so this function will no longer be needed.

## System and processor

| Function | What for | When | In WASI |
| --- | --- | --- | --- |
| `build.os` (`build` ([Deno](https://docs.deno.com/api/deno/~/Deno.build), [Ende](https://docs.ende.sh/api/ende/~/Ende.build))) | paths with `\` on Windows, the folder of the register | register, init | none |
| `build.arch` (`build` ([Deno](https://docs.deno.com/api/deno/~/Deno.build), [Ende](https://docs.ende.sh/api/ende/~/Ende.build))) | choosing the right `tsc` | tsc | none |

WASI deliberately does not say which system it is: a program is to work the same everywhere.

## Other programs

| Function | What for | When | In WASI |
| --- | --- | --- | --- |
| `Command` ([Deno](https://docs.deno.com/api/deno/~/Deno.Command), [Ende](https://docs.ende.sh/api/ende/~/Ende.Command)) | running TypeScript 7 | tsc | **none** |
| `pid` ([Deno](https://docs.deno.com/api/deno/~/Deno.pid), [Ende](https://docs.ende.sh/api/ende/~/Ende.pid)) | the number of our own process | register | **none** |
| `kill` ([Deno](https://docs.deno.com/api/deno/~/Deno.kill), [Ende](https://docs.ende.sh/api/ende/~/Ende.kill)) | stopping a server with `stop` | register | **none** |

A program in WASI can neither start nor stop other programs. For us this is no obstacle:

- `Command` will disappear together with the separate TypeScript program
- `list` and `stop` can be handled by a small host program that runs our WASM, or the server itself can accept a "finish" command

## Where this data comes from

```
host (e.g. Wasmtime)  →  arguments, variables, folders  →  our WASM
```

The host decides what the program gets. Without its consent the WASM sees not a single variable and not a single file.

## Read on

- [The command line in WASI: `.wit` files](https://github.com/WebAssembly/WASI/tree/main/proposals/cli/wit)
- [The next part: server and network](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-server-and-network)
