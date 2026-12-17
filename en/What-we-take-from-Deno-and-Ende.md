[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende) · **English**

This is a list of everything TSX-WEB takes from the runtime. It was made from the code of the engine. It serves one purpose: **to know what our WASM must be able to do** to replace Deno and Ende.

Preact and other libraries are not here. They are ordinary JavaScript and will move to a new runtime unchanged.

## Four parts

1. [Files](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-files): reading and writing on disk
2. [Program and system](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-program-and-system): arguments, variables, processes
3. [Server and network](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-server-and-network): receiving requests, the port, fetching
4. [Loading modules](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-loading-modules): running `.ts` and `.tsx` files, imports

## How to read the tables

The column **When** says what a thing is needed for:

| Word | Meaning |
| --- | --- |
| **site** | without it no page will show |
| testing | reloading and a free port in `czytaj-pisz` |
| export | `ghpages` |
| init | creating a project |
| register | `list` and `stop` |
| tsc | only the loader with TypeScript 7; will disappear with our own loader |

The column **In WASI** says whether WebAssembly has a ready standard for it: [What is WASI](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI). The names were checked in the files of [WASI 0.3](https://github.com/WebAssembly/WASI/tree/main/proposals).

Every function has links to its description in the Deno and Ende documentation.

## In short: what is needed to show a page

- read a file, list a folder, check whether a file exists
- read arguments and environment variables
- receive an HTTP request and send back a response
- load and execute `.tsx` files

WASI has the first three. The fourth needs a **JavaScript engine**, and that is the largest part of the work: [What WASM must contain](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain).

## Keeping the list up to date

Whoever adds a new `Deno.…` call to the engine adds it here too. This prints all the calls:

```sh
git grep -nE "Deno\.[a-zA-Z]+" -- "*.ts" "*.tsx" ":!types"
```
