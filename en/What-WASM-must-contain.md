[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM) · **English**

Conclusions from [the list](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende): what TSX-WEB's own runtime should consist of, what is ready and what is missing.

## Three layers

| Layer | What it is responsible for | Where to get it |
| --- | --- | --- |
| 1. system | files, network, variables, clock | the [WASI](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI) standard |
| 2. modules | find a file, fetch it, turn TSX into JavaScript | our own Rust code and the [loader](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader) |
| 3. JavaScript engine | execute pages and components on the server | a ready engine; we do not write our own |

## Layer 1: almost everything is there

To show a page, this much of WASI 0.3 is enough:

- `wasi:filesystem`: `open-at`, `read-via-stream`, `read-directory`, `stat-at`
- `wasi:cli`: `get-arguments`, `get-environment`, `stdout`
- `wasi:http`: receiving requests, and `client` for fetching packages
- `wasi:clocks` and `wasi:random`: time and random numbers

**What WASI lacks** and we use today:

| Missing | What it was for | What to do about it |
| --- | --- | --- |
| running programs | TypeScript 7 | will disappear with our own loader |
| process number, stopping | `list`, `stop` | the host, or a "finish" command in the server |
| file locks | the register of servers | the host, or asking the port whether it answers |
| watching files for changes | `czytaj-pisz` | checking dates every moment, or the host |
| the name of the system | Windows paths | WASI has one way of writing paths, with `/` |
| setting variables | the port for `deno serve` | not needed; we will open the port ourselves |
| a temporary folder | files for TypeScript 7 | will disappear with our own loader |

None of these gaps prevents showing a page.

## Layer 2: to be written

- the import map from `deno.json`
- fetching from JSR and `https://`, and a cache on disk
- turning TS and TSX into JavaScript
- CSS and other files as text

## Layer 3: the JavaScript engine

A page in TSX is a program. For HTML to come out of it, something must **execute** that program. Deno and Ende contain the V8 engine, the same one as Chrome. The system functions of layer 1 alone will not replace it.

Engines that come into play:

| Engine | Language | Worth knowing |
| --- | --- | --- |
| [StarlingMonkey](https://github.com/bytecodealliance/StarlingMonkey) | C++ | Firefox's SpiderMonkey prepared for WASM and WASI; has `fetch`, `URL`, `Request`, `Response` |
| [QuickJS](https://bellard.org/quickjs/) | C | small, easy to embed |
| [Boa](https://boajs.dev/) | Rust | entirely in Rust; only the engine, Web APIs must be added |
| [V8](https://v8.dev/) | C++ | the fastest, but for an ordinary program, not for WASM |

## Three possible ways

1. **WASM only for the loader.** Deno or Ende still executes JavaScript. This is [goal 1](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader).
2. **Our own host program in Rust** with a JavaScript engine inside. Full speed and access to the system, but a separate file for every system.
3. **Everything in WASM**, engine included. One file for all systems, run by [Wasmtime](https://wasmtime.dev/) or another program with WASI. JavaScript is then slower, because an engine inside WASM cannot create machine code on the fly (JIT) in the usual way.

The second and third ways share layer 2, so work on the loader will be useful in both.

## The shortest trial

Before the whole exists, the idea itself can be tested:

1. one TSX page, already turned into JavaScript
2. a JavaScript engine in WASM
3. an HTML response to one request

Hono, which the engine uses, has such an example: [Hono in WebAssembly with WASI](https://hono.dev/docs/getting-started/webassembly-wasi). Its build tools use npm, so it serves as a model, not as a ready solution.

## Read on

- [What is WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WebAssembly)
- [What is WASI](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI)
- [JavaScript in WebAssembly: an article by the Bytecode Alliance](https://bytecodealliance.org/articles/making-javascript-run-fast-on-webassembly)
