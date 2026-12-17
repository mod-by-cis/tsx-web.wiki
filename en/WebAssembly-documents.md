[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Dokumentacja-WebAssembly) · **English**

WebAssembly has many official documents, and it is easy to get lost in them. Here is **which one is for what** and when to open it.

## Three standards

The first describes WebAssembly itself, the next two how it connects with the world:

| Document | What it describes | When to read it |
| --- | --- | --- |
| [Core](https://webassembly.github.io/spec/core/) | the file format, instructions, validation and execution | you write a compiler or an engine |
| [JavaScript Interface](https://webassembly.github.io/spec/js-api/index.html) | the `WebAssembly` object in JavaScript: `compile`, `instantiate`, `Memory`, `Table` | you load `.wasm` from JavaScript |
| [Web API](https://webassembly.github.io/spec/web-api/index.html) | loading straight from the network: `compileStreaming`, `instantiateStreaming` | the browser fetches the `.wasm` file |

An important detail from the Web API: the server must send the file with the type `application/wasm`. Otherwise `instantiateStreaming` reports an error.

The source of these documents and the tests: [WebAssembly/spec](https://github.com/WebAssembly/spec).

## WASI: outside the browser

| Document | What it holds |
| --- | --- |
| [The WASI repository](https://github.com/WebAssembly/WASI/tree/main) | a description of the standard and `.wit` files with functions |
| [The list of proposals](https://github.com/WebAssembly/WASI/blob/main/docs/Proposals.md) | what is ready and what is only being made |

Explanation: [What is WASI](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI).

## Agreements and ideas

| Document | What it holds |
| --- | --- |
| [tool-conventions](https://github.com/WebAssembly/tool-conventions) | agreements between tools: how to link files, how to store debugging data. Not a standard, but compilers keep to it |
| [design](https://github.com/WebAssembly/design) | the original assumptions and the reasons for them. Part of it is out of date, because the standard has replaced it |
| [FAQ](https://webassembly.org/docs/faq/) | short answers, e.g. why JavaScript alone is not enough |
| [Proposals](https://github.com/WebAssembly/proposals) | new abilities of WebAssembly itself |

## Who runs it

- **The W3C WebAssembly Working Group** announces the standards. Its [plan of work](https://www.w3.org/2026/06/webassembly-wg.html) runs from August 2026 to August 2028. It covers the three standards at the top of this page, and also the component model once that is ready.
- **[The Community Group](https://www.w3.org/community/webassembly/)** is an open group where proposals are made. Work on WASI happens here too.

Every proposal goes through phases from 0 to 5. Phase 5 is a finished standard.

## Where to start

1. [MDN](https://developer.mozilla.org/en-US/docs/WebAssembly): ideas and examples
2. [FAQ](https://webassembly.org/docs/faq/): why it was made
3. JavaScript Interface and Web API: when you load your own file
4. Core: only when you need a detail

## Read on

- [Wasm 3.0: what is new](https://webassembly.org/news/2025-09-17-wasm-3.0/)
- [WABT](https://github.com/WebAssembly/wabt): turning `.wasm` into text and back
- [Binaryen](https://github.com/WebAssembly/binaryen): making `.wasm` files smaller
