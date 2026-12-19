[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader) · **English**

The browser understands JavaScript. You write in TypeScript and TSX. The **loader** is the part that turns one into the other when the site starts.

## What it does exactly

In goes:

```tsx
function Counter( { from }: { from: number } ) {
	return <b>{from}</b>;
}
```

Out comes:

```js
import { jsx as _jsx } from "preact/jsx-runtime";
function Counter( { from } ) {
	return _jsx( "b", { children: from } );
}
```

Three actions:

1. it removes types, e.g. `: { from: number }`
2. it turns TSX tags into ordinary function calls
3. it adds a source map, thanks to which the tools in the browser show your original file

The loader **does not check types**. The editor and `deno check` do that.

## The way to the goal

| Stage | Loader | What it needs |
| --- | --- | --- |
| now, for convenience | `"@deno/loader with node:fs"` | the `node:` modules built into Deno |
| now, as a stopgap | `"loader without node"` | TypeScript 7, e.g. from the VS Code extension |
| goal | **tsx-web loader** | nothing |

Our own loader will take the place of TypeScript 7 under the same name, `"loader without node"`. Projects that use it will change nothing.

## What our own loader does not need

This makes things much easier. Turning code is **text in, text out**. The engine reads the files, and the loader receives ready text. So the WASM itself does not have to reach for the disk, the network or the system.

Today's `@deno/loader` is also written in Rust and is also WASM. It needs `node:` modules because **it reads files by itself**. When reading stays on our side, that reason disappears.

## What we can use

There is no need to write a parser from scratch. Ready-made Rust libraries exist:

| Library | What it is |
| --- | --- |
| [Oxc](https://oxc.rs/) | a parser and transformer of JavaScript, TypeScript and JSX; [code](https://github.com/oxc-project/oxc) |
| [SWC](https://swc.rs/) | the same task, an older project; [code](https://github.com/swc-project/swc) |
| [deno_ast](https://github.com/denoland/deno_ast) | a layer on top of SWC, used by Deno itself |

[wasm-bindgen](https://wasm-bindgen.github.io/wasm-bindgen/) connects Rust with JavaScript: it passes texts and objects, not only numbers.

## A possible step in between

Two ready-made paths, both still experimental and not yet tried in 🌐️TSX-WEB:

- **TypeScript 7.1 in WASM.** TypeScript 7.1 has been stable since 17 December 2026 ([announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)). It has a trial package, `@typescript/typescript-wasip1-wasm`, with the compiler in one file, `lib/tsc.wasm`. It runs through [WASI](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI), without a separate program for each system. It could replace `tsc.exe` before our own loader exists.
- **tsrs.** TypeScript ported from Go to Rust; a Cloudflare and VoidZero project announced on 20 October 2026 ([announcement](https://blog.cloudflare.com/typescript-rust-port/)). It has a WASM version (`@tsrs/wasm`) without Go's garbage collector. A candidate for full type checking in the PWA.

## Where it is in the code

- [`core/loader/select.ts`](https://github.com/mod-by-cis/tsx-web/blob/main/core/loader/select.ts): choosing the loader, and what a loader must accept and return
- [`core/loader/without-node.ts`](https://github.com/mod-by-cis/tsx-web/blob/main/core/loader/without-node.ts): the place our own loader will take
- [`core/loader/with-node.ts`](https://github.com/mod-by-cis/tsx-web/blob/main/core/loader/with-node.ts): the current default loader

## Read on

- [Goal 2: independence from the runtime](https://github.com/mod-by-cis/tsx-web/wiki/Goal-2-independence-from-the-runtime)
- [What is TSX](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX)
