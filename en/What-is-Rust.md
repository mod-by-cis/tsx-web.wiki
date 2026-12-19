[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Rust) · **English**

Rust is a language for writing fast and safe programs. In 🌐️TSX-WEB it has one task: **making WebAssembly**.

```rust
pub fn add(a: i32, b: i32) -> i32 {
	a + b
}
```

## Why Rust for WASM

- **Small files.** Rust adds no runtime of its own and no memory tidying in the background.
- **The compiler finds memory errors** before anything runs.
- **Ready tools.** The compiler itself can make a `.wasm` file.
- **Ready parts for the loader.** The TypeScript parsers [Oxc](https://oxc.rs/) and [SWC](https://swc.rs/) are written in Rust.

## In 🌐️TSX-WEB

An ordinary site does not need Rust. It is useful in two situations:

1. **Developing 🌐️TSX-WEB**: [our own loader](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader) and [our own runtime](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain)
2. **Your site**, when something takes long to compute, e.g. the layout of a large graph

## From Rust to the browser

A function for JavaScript is marked with [wasm-bindgen](https://wasm-bindgen.github.io/wasm-bindgen/):

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn greet(name: &str) -> String {
	format!("Hello, {name}!")
}
```

Building, when `Cargo.toml` has `crate-type = ["cdylib"]` and the `wasm-bindgen` dependency:

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli
cargo build --release --target wasm32-unknown-unknown
wasm-bindgen --target web --out-dir pkg target/wasm32-unknown-unknown/release/my_package.wasm
```

The `pkg` folder then holds a `.wasm` file, a `.js` file that loads it, and a `.d.ts` file with types. Node and npm are not needed for this.

You run the first two commands once. The version of `wasm-bindgen-cli` and the version of `wasm-bindgen` in `Cargo.toml` must be the same.

## Three build targets

| Target | For whom |
| --- | --- |
| `wasm32-unknown-unknown` | browser, Deno, Ende: the program gets only what JavaScript gives it |
| `wasm32-wasip1` | [WASI](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI) 0.1 |
| `wasm32-wasip2` | WASI 0.2, components |

The first is enough for our own loader. Our own runtime will need a target with WASI.

## Read on

- [The Rust site](https://rust-lang.org/) and [installation](https://rust-lang.org/tools/install/)
- [The book "The Rust Programming Language"](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rust and WebAssembly, MDN](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Rust_to_Wasm)
- [The list of build targets](https://doc.rust-lang.org/rustc/platform-support.html)
