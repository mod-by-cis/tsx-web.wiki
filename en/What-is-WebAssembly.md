[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WebAssembly) · **English**

WebAssembly, **WASM** for short, is a format of ready programs that the browser runs alongside JavaScript. You write the program in another language, e.g. [Rust](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Rust), and a compiler makes a `.wasm` file of it.

## What it looks like

The same program in text form (`.wat`), readable for people:

```wat
(module
	(func (export "add") (param i32 i32) (result i32)
		local.get 0
		local.get 1
		i32.add))
```

Using it in JavaScript:

```js
const { instance } = await WebAssembly.instantiateStreaming( fetch( "/add.wasm" ) );
instance.exports.add( 2, 3 ); // 5
```

## What for

- **Speed.** The code is close to what a processor understands.
- **Other languages.** Existing code in Rust, C or Go can run in the browser.
- **One file everywhere.** The same `.wasm` runs on Windows, on Linux and on a phone.
- **Safety.** The program is closed in. It reaches only for what the host gave it.

## What it does not do

- It does not replace JavaScript. The two work together.
- It does not see the page directly. It asks JavaScript to change the HTML.
- By itself it reads neither files nor the network. Outside the browser, [WASI](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI) gives it that.

## In 🌐️TSX-WEB

Today we use WASM indirectly: `@deno/loader` is a Rust program compiled to WASM.

In the future there is to be more of it:

1. [our own loader](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader) in WASM
2. [our own runtime](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain), which will run the whole site

Hence the name too: the "web" in 🌐️TSX-WEB is also **Web**Assembly.

### Your own `.wasm` file today

Put it in `web/assets/` and load it in a [hydrated component](https://github.com/mod-by-cis/tsx-web/wiki/Hydration):

```ts
const bytes = await ( await fetch( "/add.wasm" ) ).arrayBuffer();
const { instance } = await WebAssembly.instantiate( bytes );
```

This differs from the form at the top of the page. The 🌐️TSX-WEB server does not yet mark `.wasm` files with the type `application/wasm`, which `instantiateStreaming` requires.

## Read on

- [WebAssembly documents](https://github.com/mod-by-cis/tsx-web/wiki/WebAssembly-documents): a guide to the official documents, which is for what
- [WebAssembly on MDN](https://developer.mozilla.org/en-US/docs/WebAssembly): the best place to start
- [Questions and answers](https://webassembly.org/docs/faq/)
- [Which browsers can do what](https://webassembly.org/features/)
- [WebAssembly in Deno](https://docs.deno.com/runtime/reference/wasm/): there you can import a `.wasm` file like an ordinary module
- [How to make `.wasm` from Rust, MDN](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Rust_to_Wasm)
