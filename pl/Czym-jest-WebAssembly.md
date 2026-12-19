**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WebAssembly)

WebAssembly, w skrócie **WASM**, to format gotowych programów, które przeglądarka uruchamia obok JavaScriptu. Program piszesz w innym języku, np. w [Rust](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Rust), a kompilator robi z niego plik `.wasm`.

## Jak to wygląda

Ten sam program w postaci tekstowej (`.wat`), czytelnej dla człowieka:

```wat
(module
	(func (export "dodaj") (param i32 i32) (result i32)
		local.get 0
		local.get 1
		i32.add))
```

Użycie w JavaScripcie:

```js
const { instance } = await WebAssembly.instantiateStreaming( fetch( "/dodaj.wasm" ) );
instance.exports.dodaj( 2, 3 ); // 5
```

## Po co

- **Szybkość.** Kod jest blisko tego, co rozumie procesor.
- **Inne języki.** Istniejący kod w Rust, C albo Go może działać w przeglądarce.
- **Jeden plik wszędzie.** Ten sam `.wasm` działa w Windows, Linuksie i na telefonie.
- **Bezpieczeństwo.** Program jest zamknięty. Sięga tylko do tego, co dostał od gospodarza.

## Czego nie robi

- Nie zastępuje JavaScriptu. Oba działają razem.
- Nie widzi strony wprost. O zmianę w HTML prosi JavaScript.
- Sam z siebie nie czyta plików ani sieci. Poza przeglądarką daje mu to [WASI](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI).

## W 🌐️TSX-WEB

Dziś używamy WASM pośrednio: `@deno/loader` to program w Rust skompilowany do WASM.

W przyszłości ma go być więcej:

1. [własny loader](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader) w WASM
2. [własne środowisko](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM), które uruchomi całą stronę

Stąd też nazwa: „web” w 🌐️TSX-WEB to także **Web**Assembly.

### Własny plik `.wasm` już teraz

Połóż go w `web/assets/` i wczytaj w [ożywianym komponencie](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration):

```ts
const bajty = await ( await fetch( "/dodaj.wasm" ) ).arrayBuffer();
const { instance } = await WebAssembly.instantiate( bajty );
```

To inny zapis niż na górze strony. Serwer 🌐️TSX-WEB nie oznacza jeszcze plików `.wasm` typem `application/wasm`, którego wymaga `instantiateStreaming`.

## Czytaj dalej

- [Dokumentacja WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/Dokumentacja-WebAssembly): przewodnik po oficjalnych dokumentach, który do czego
- [WebAssembly w MDN](https://developer.mozilla.org/en-US/docs/WebAssembly): najlepsze miejsce na początek
- [Pytania i odpowiedzi](https://webassembly.org/docs/faq/)
- [Które przeglądarki co umieją](https://webassembly.org/features/)
- [WebAssembly w Deno](https://docs.deno.com/runtime/reference/wasm/): plik `.wasm` można tam importować jak zwykły moduł
- [Jak zrobić `.wasm` z Rust, MDN](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Rust_to_Wasm)
