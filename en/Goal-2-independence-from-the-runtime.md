[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Cel-2-niezależność-od-środowiska) · **English**

A **runtime** is the program that runs 🌐️TSX-WEB: it reads files from disk, receives requests from the network and executes JavaScript. Today that is Deno.

## Three runtimes

| Runtime | Role | State |
| --- | --- | --- |
| [Deno](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Deno) | for now | works |
| [Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Ende) | Deno without Node and npm | in preparation |
| our own, in WebAssembly | the default in the end, in the browser as a PWA | does not exist yet |

## Why our own

- **Nothing superfluous.** Out of dozens of Deno functions we use a small part: [the list](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende).
- **Nothing of someone else's that will change.** A new version of Deno or Ende will not break your site.
- **The same everywhere.** One WASM file instead of a separate program for Windows, Linux and Mac.

## Who runs JavaScript

In the PWA the browser runs the pages' JavaScript, and our WASM core does the rest: it turns TSX into JS, picks pages and collects CSS. We do not embed a JavaScript engine of our own (e.g. V8 through `deno_core`): it is technical debt, against the goal.

## What already serves this goal

- The pages and components of a project do not call `Deno.…`. Only the engine does, so a project does not depend on the runtime.
- The engine uses browser standards (`URL`, `Request`, `Response`) whenever it can. They work the same in every runtime.
- The server is an ordinary function: it gets a request and gives back a response. `deno serve`, `ende serve` and WASI all share that agreement.
- The loader without Node uses not a single `node:` module.

## Why Deno and Ende together

Ende lets you write `Deno.readTextFile` instead of `Ende.readTextFile`: the name `Deno` stays in it for good ([Coming from Deno](https://docs.ende.sh/runtime/getting_started/coming_from_deno/)). So one code base serves both runtimes, and the list is shared.

Ende has no `node:` modules. It therefore needs the setting `loader = "loader without node"`.

## Read on

- [What we take from Deno and Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende)
- [What WASM must contain](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain)
- [WinterTC](https://wintertc.org/): the group that agrees on common functions of server runtimes
