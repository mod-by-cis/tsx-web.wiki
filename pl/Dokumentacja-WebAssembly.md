**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/WebAssembly-documents)

WebAssembly ma wiele oficjalnych dokumentów i łatwo się w nich zgubić. Tu jest, **który do czego służy** i kiedy do niego zajrzeć.

## Trzy standardy

Pierwszy opisuje sam WebAssembly, dwa następne jego połączenie ze światem:

| Dokument | Co opisuje | Kiedy czytać |
| --- | --- | --- |
| [Core](https://webassembly.github.io/spec/core/) | format pliku, instrukcje, sprawdzanie i wykonywanie | piszesz kompilator albo silnik |
| [JavaScript Interface](https://webassembly.github.io/spec/js-api/index.html) | obiekt `WebAssembly` w JavaScripcie: `compile`, `instantiate`, `Memory`, `Table` | wczytujesz `.wasm` z JavaScriptu |
| [Web API](https://webassembly.github.io/spec/web-api/index.html) | wczytywanie wprost z sieci: `compileStreaming`, `instantiateStreaming` | plik `.wasm` pobiera przeglądarka |

Ważny szczegół z Web API: serwer musi wysłać plik z typem `application/wasm`. Inaczej `instantiateStreaming` zgłosi błąd.

Źródło tych dokumentów i testy: [WebAssembly/spec](https://github.com/WebAssembly/spec).

## WASI: poza przeglądarką

| Dokument | Co zawiera |
| --- | --- |
| [Repozytorium WASI](https://github.com/WebAssembly/WASI/tree/main) | opis standardu i pliki `.wit` z funkcjami |
| [Lista propozycji](https://github.com/WebAssembly/WASI/blob/main/docs/Proposals.md) | co jest gotowe, a co dopiero powstaje |

Wyjaśnienie: [Czym jest WASI](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI).

## Umowy i pomysły

| Dokument | Co zawiera |
| --- | --- |
| [tool-conventions](https://github.com/WebAssembly/tool-conventions) | umowy między narzędziami: jak łączyć pliki, jak zapisywać dane do debugowania. To nie standard, ale kompilatory się tego trzymają |
| [design](https://github.com/WebAssembly/design) | pierwotne założenia i ich uzasadnienie. Część jest już nieaktualna, bo zastąpił ją standard |
| [FAQ](https://webassembly.org/docs/faq/) | krótkie odpowiedzi, np. dlaczego nie samo JavaScript |
| [Propozycje](https://github.com/WebAssembly/proposals) | nowe możliwości samego WebAssembly |

## Kto tym kieruje

- **W3C WebAssembly Working Group** ogłasza standardy. Jej [plan prac](https://www.w3.org/2026/06/webassembly-wg.html) obowiązuje od sierpnia 2026 do sierpnia 2028. Są w nim trzy standardy z góry tej strony, a także model komponentów, gdy będzie gotowy.
- **[Community Group](https://www.w3.org/community/webassembly/)** to otwarta grupa, w której powstają propozycje. Tu pracuje się także nad WASI.

Każda propozycja przechodzi fazy od 0 do 5. Faza 5 to gotowy standard.

## Od czego zacząć

1. [MDN](https://developer.mozilla.org/en-US/docs/WebAssembly): pojęcia i przykłady
2. [FAQ](https://webassembly.org/docs/faq/): po co to powstało
3. JavaScript Interface i Web API: gdy wczytujesz własny plik
4. Core: dopiero gdy potrzebny jest szczegół

## Czytaj dalej

- [Wasm 3.0: co nowego](https://webassembly.org/news/2025-09-17-wasm-3.0/)
- [WABT](https://github.com/WebAssembly/wabt): zamiana `.wasm` na tekst i z powrotem
- [Binaryen](https://github.com/WebAssembly/binaryen): zmniejszanie plików `.wasm`
