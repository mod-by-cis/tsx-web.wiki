**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Rust)

Rust to język do pisania szybkich i bezpiecznych programów. W 🌐️TSX-WEB ma jedno zadanie: **tworzyć WebAssembly**.

```rust
pub fn dodaj(a: i32, b: i32) -> i32 {
	a + b
}
```

## Dlaczego Rust do WASM

- **Małe pliki.** Rust nie dokłada własnego środowiska ani sprzątania pamięci w tle.
- **Błędy pamięci wykrywa kompilator**, jeszcze przed uruchomieniem.
- **Gotowe narzędzia.** Kompilator sam umie zrobić plik `.wasm`.
- **Gotowe części do loadera.** Parsery TypeScriptu [Oxc](https://oxc.rs/) i [SWC](https://swc.rs/) są napisane właśnie w Rust.

## W 🌐️TSX-WEB

Zwykła strona Rust nie potrzebuje. Przyda się w dwóch sytuacjach:

1. **Rozwój 🌐️TSX-WEB**: [własny loader](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader) i [własne środowisko](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM)
2. **Twoja strona**, gdy coś liczy długo, np. układ dużego grafu

## Od Rust do przeglądarki

Funkcję dla JavaScriptu oznacza się przez [wasm-bindgen](https://wasm-bindgen.github.io/wasm-bindgen/):

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn powitaj(imie: &str) -> String {
	format!("Cześć, {imie}!")
}
```

Budowanie, gdy w `Cargo.toml` jest `crate-type = ["cdylib"]` i zależność `wasm-bindgen`:

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli
cargo build --release --target wasm32-unknown-unknown
wasm-bindgen --target web --out-dir pkg target/wasm32-unknown-unknown/release/moja_paczka.wasm
```

W folderze `pkg` powstają: plik `.wasm`, plik `.js`, który go wczytuje, i `.d.ts` z typami. Node i npm nie są do tego potrzebne.

Dwa pierwsze polecenia wykonujesz raz. Wersja `wasm-bindgen-cli` i wersja `wasm-bindgen` w `Cargo.toml` muszą być takie same.

## Trzy cele budowania

| Cel | Dla kogo |
| --- | --- |
| `wasm32-unknown-unknown` | przeglądarka, Deno, Ende: program dostaje tylko to, co poda JavaScript |
| `wasm32-wasip1` | [WASI](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI) 0.1 |
| `wasm32-wasip2` | WASI 0.2, komponenty |

Dla własnego loadera wystarczy pierwszy. Dla własnego środowiska potrzebny będzie cel z WASI.

## Czytaj dalej

- [Strona Rust](https://rust-lang.org/) i [instalacja](https://rust-lang.org/tools/install/)
- [Książka „Język programowania Rust”, polskie tłumaczenie](https://github.com/paytchoo/book-pl) i [oryginał](https://doc.rust-lang.org/book/)
- [Rust na przykładach](https://doc.rust-lang.org/rust-by-example/)
- [Rust i WebAssembly, MDN](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Rust_to_Wasm)
- [Lista celów budowania](https://doc.rust-lang.org/rustc/platform-support.html)
