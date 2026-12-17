[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Cele) · **English**

TSX-WEB has two goals. The first is the main one; the second grows out of it.

## 1. Our own loader

Written in [Rust](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Rust), compiled to [WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WebAssembly). It is to turn TypeScript and TSX into JavaScript for the browser by itself. Without Node, without npm, without separate programs to install.

Details: [Goal 1: our own loader](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader).

## 2. Independence from the runtime

The same project is to run in Deno, in Ende and in **TSX-WEB's own runtime**, which will be the default in the end.

Details: [Goal 2: independence from the runtime](https://github.com/mod-by-cis/tsx-web/wiki/Goal-2-independence-from-the-runtime).

## How to go about it

To replace Deno and Ende, we first have to know exactly **what we take from them**. Every such thing must be in our WASM or stop being needed.

1. [What we take from Deno and Ende](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende): a full list, made from the code
2. [What WASM must contain](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain): conclusions from that list

## Where things stand

| Thing | State |
| --- | --- |
| Deno | works; TSX-WEB is developed and checked here |
| Ende | the code is written for it, but has not been run in it yet |
| loader without Node | works, uses TypeScript 7 |
| our own loader | does not exist yet |
| our own runtime | does not exist yet |
