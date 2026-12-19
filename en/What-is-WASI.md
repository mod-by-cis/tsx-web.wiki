[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI) · **English**

WebAssembly by itself can do nothing but compute. **WASI** is a standard that gives it files, the network and a clock **outside the browser**: on a server and in a terminal.

```
in a browser:        WASM  ↔  JavaScript  ↔  page
without a browser:   WASM  ↔  WASI        ↔  files, network, clock
```

## How it works

A WASM program says: "I need a function that opens a file". The **host**, the program that runs it, supplies that function. WASI sets what the function is called and what it accepts. Thanks to this the same `.wasm` file works with different hosts.

Hosts: [Wasmtime](https://wasmtime.dev/), [WasmEdge](https://wasmedge.org/), [Wasmer](https://wasmer.io/) and others.

## Versions

| Version | What it brought |
| --- | --- |
| 0.1 | the first, similar to functions of the Unix system; still the most widely supported |
| 0.2 | the component model: larger parts described in `.wit` files |
| 0.3 | working without waiting: streams and `async` functions |

## What exists already

As of the [list of proposals](https://github.com/WebAssembly/WASI/blob/main/docs/Proposals.md), December 2026:

| Part | What it is responsible for | Phase |
| --- | --- | --- |
| `wasi:filesystem` | files and folders | 3 |
| `wasi:http` | server and fetching | 3 |
| `wasi:sockets` | network connections | 3 |
| `wasi:cli` | arguments, variables, terminal | 3 |
| `wasi:clocks` | time | 3 |
| `wasi:random` | random numbers | 3 |

Phase 3 means: the description is ready, and programs that use it are being made. No part has reached phase 5, a full standard, yet.

## What is missing

You cannot run another program, stop a process or lock a file. What this means for us: [What WASM must contain](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain).

## How to read `.wit` files

WIT is a language for describing functions. It holds no behaviour, much like [type definitions](https://github.com/mod-by-cis/tsx-web/wiki/Type-definitions):

```wit
interface environment {
	get-arguments: func() -> list<string>;
}
```

That is: the function `get-arguments` accepts nothing and gives back a list of texts.

## In 🌐️TSX-WEB

WASI is the basis of [our own runtime](https://github.com/mod-by-cis/tsx-web/wiki/Goal-2-independence-from-the-runtime). The trial `tsc.wasm` from TypeScript 7.1 also works through WASI: [Goal 1](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader#a-possible-step-in-between).

## Read on

- [The WASI repository](https://github.com/WebAssembly/WASI/tree/main)
- [wasi.dev](https://wasi.dev/): an introduction
- [The component model: a handbook](https://component-model.bytecodealliance.org/)
- [The WIT language](https://component-model.bytecodealliance.org/design/wit.html)
