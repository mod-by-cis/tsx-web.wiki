[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-serwer-i-sieć) · **English**

How 🌐️TSX-WEB talks to the browser and to the internet. Part of the list [What we take from Deno and Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende).

## The server

The engine does not open a port by itself. It hands the runtime an object with two functions:

```ts
export default {
	fetch( request: Request ): Response { … },
	onListen( address ) { … },
};
```

`deno serve` and `ende serve` open the port and call `fetch` for every request.

| Thing | What for | When | In WASI |
| --- | --- | --- | --- |
| [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/) and [`ende serve`](https://docs.ende.sh/runtime/reference/cli/serve/) | opening the port, handling HTTP | **site** | the world `wasi:http/service` |
| `fetch` in `export default` | answering a request | **site** | the function `handle` |
| `onListen` | learning the address once the port is open | register | none; the host knows it |
| `listen` ([Deno](https://docs.deno.com/api/deno/~/Deno.listen), [Ende](https://docs.ende.sh/api/ende/~/Ende.listen)) | checking whether a port is free | testing | `tcp-socket`: `bind` and `listen` |
| the errors `AddrInUse` and `PermissionDenied` | port in use or reserved | testing | `address-in-use`, `access-denied` |

The agreement "a request goes in, a response comes out" is the same in WASI as in Deno. This is the easiest part of the move.

## Reloading the page

| Thing | What for | When | In WASI |
| --- | --- | --- | --- |
| [`--watch`](https://docs.deno.com/runtime/run/watch_mode/) | a fresh start after a file changes | testing | **none** |
| `ReadableStream` in a response | an open connection from which the browser learns of a restart | testing | `stream` in the body of a response |

Either the host must watch for file changes, or the server itself, by checking dates every moment with `stat-at`.

## Fetching

| Thing | What for | When | In WASI |
| --- | --- | --- | --- |
| [`fetch`](https://docs.deno.com/api/web/~/fetch) | files of the package from JSR for TypeScript 7 | tsc | `wasi:http/client`: `send` |
| `fetch` with a `file:` address | copying `types/` when `init` runs from disk | init | `open-at` |
| [`caches`](https://docs.deno.com/api/web/~/caches) | remembering fetched files, working offline | tsc | none; ordinary files |

## Standards from the browser

These things are not in `Deno.…`, because browsers and servers share them. Our own runtime must have them too:

| Thing | What for |
| --- | --- |
| `URL` | addresses of pages and files |
| `Request`, `Response`, `Headers` | the HTTP conversation |
| `ReadableStream` | sending piece by piece |
| `TextEncoder`, `TextDecoder` | text to bytes and back |
| `crypto.randomUUID` | a mark identifying one run of the server |
| `setTimeout` | waiting a moment |
| `console` | messages in the terminal |

Descriptions: [Web APIs on MDN](https://developer.mozilla.org/en-US/docs/Web/API). [WinterTC](https://wintertc.org/) agrees on a common list for servers.

## Read on

- [HTTP in WASI: `.wit` files](https://github.com/WebAssembly/WASI/tree/main/proposals/http/wit)
- [Network sockets in WASI](https://github.com/WebAssembly/WASI/tree/main/proposals/sockets/wit)
- [The next part: loading modules](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-loading-modules)
