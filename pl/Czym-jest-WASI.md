**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-WASI)

WebAssembly sam z siebie nie umie nic poza liczeniem. **WASI** to standard, który daje mu pliki, sieć i zegar **poza przeglądarką**: na serwerze i w terminalu.

```
przeglądarka:    WASM  ↔  JavaScript  ↔  strona
bez przeglądarki: WASM  ↔  WASI        ↔  pliki, sieć, zegar
```

## Jak to działa

Program w WASM mówi: „potrzebuję funkcji, która otwiera plik”. **Gospodarz**, czyli program, który go uruchamia, tę funkcję podaje. WASI ustala, jak ta funkcja się nazywa i co przyjmuje. Dzięki temu ten sam plik `.wasm` działa u różnych gospodarzy.

Gospodarze: [Wasmtime](https://wasmtime.dev/), [WasmEdge](https://wasmedge.org/), [Wasmer](https://wasmer.io/) i inni.

## Wersje

| Wersja | Co wniosła |
| --- | --- |
| 0.1 | pierwsza, podobna do funkcji systemu Unix; wciąż najszerzej obsługiwana |
| 0.2 | model komponentów: większe części z opisem w plikach `.wit` |
| 0.3 | praca bez czekania: strumienie i funkcje `async` |

## Co już jest

Stan z [listy propozycji](https://github.com/WebAssembly/WASI/blob/main/docs/Proposals.md), grudzień 2026:

| Część | Za co odpowiada | Faza |
| --- | --- | --- |
| `wasi:filesystem` | pliki i foldery | 3 |
| `wasi:http` | serwer i pobieranie | 3 |
| `wasi:sockets` | połączenia sieciowe | 3 |
| `wasi:cli` | argumenty, zmienne, terminal | 3 |
| `wasi:clocks` | czas | 3 |
| `wasi:random` | liczby losowe | 3 |

Faza 3 znaczy: opis jest gotowy i powstają programy, które go używają. Żadna część nie ma jeszcze fazy 5, czyli pełnego standardu.

## Czego nie ma

Nie można uruchomić innego programu, zatrzymać procesu ani zablokować pliku. Co to znaczy dla nas: [Co musi zawierać WASM](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM).

## Jak czytać pliki `.wit`

WIT to język opisu funkcji. Nie zawiera działania, podobnie jak [definicje typów](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów):

```wit
interface environment {
	get-arguments: func() -> list<string>;
}
```

Czyli: funkcja `get-arguments` nic nie przyjmuje i oddaje listę napisów.

## W 🌐️TSX-WEB

WASI jest podstawą [własnego środowiska](https://github.com/mod-by-cis/tsx-web/wiki/Cel-2-niezależność-od-środowiska). Przez WASI działa też próbny `tsc.wasm` z TypeScriptu 7.1: [Cel 1](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader#możliwy-krok-pośredni).

## Czytaj dalej

- [Repozytorium WASI](https://github.com/WebAssembly/WASI/tree/main)
- [wasi.dev](https://wasi.dev/): wprowadzenie
- [Model komponentów: podręcznik](https://component-model.bytecodealliance.org/)
- [Język WIT](https://component-model.bytecodealliance.org/design/wit.html)
