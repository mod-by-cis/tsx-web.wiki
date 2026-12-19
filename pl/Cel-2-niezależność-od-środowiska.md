**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Goal-2-independence-from-the-runtime)

**Środowisko** to program, który uruchamia 🌐️TSX-WEB: czyta pliki z dysku, odbiera zapytania z sieci i wykonuje JavaScript. Dziś jest nim Deno.

## Trzy środowiska

| Środowisko | Rola | Stan |
| --- | --- | --- |
| [Deno](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Deno) | na teraz | działa |
| [Ende](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Ende) | Deno bez Node i npm | w przygotowaniu |
| własne, w WebAssembly | docelowo domyślne, w przeglądarce jako PWA | jeszcze go nie ma |

## Dlaczego własne

- **Nic zbędnego.** Z dziesiątek funkcji Deno używamy małej części: [spis](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende).
- **Nic cudzego, co się zmieni.** Nowa wersja Deno albo Ende nie zepsuje Twojej strony.
- **Wszędzie tak samo.** Jeden plik WASM zamiast osobnego programu dla Windows, Linuksa i Maca.

## Kto wykonuje JavaScript

W PWA JavaScript stron wykonuje przeglądarka, a nasz rdzeń w WASM robi resztę: tłumaczy TSX, wybiera strony, zbiera CSS. Własnego silnika JavaScript nie wbudowujemy (np. V8 przez `deno_core`): to dług technologiczny, sprzeczny z celem.

## Co już temu służy

- Strony i komponenty projektu nie wołają `Deno.…`. Robi to tylko silnik, więc projekt nie zależy od środowiska.
- Silnik używa standardów z przeglądarki (`URL`, `Request`, `Response`), gdy tylko się da. Działają tak samo w każdym środowisku.
- Serwer to zwykła funkcja: dostaje zapytanie, oddaje odpowiedź. Taką samą umowę mają `deno serve`, `ende serve` i WASI.
- Loader bez Node nie używa ani jednego modułu `node:`.

## Dlaczego Deno i Ende razem

Ende pozwala pisać `Deno.readTextFile` zamiast `Ende.readTextFile`: nazwa `Deno` zostaje w nim na stałe ([Coming from Deno](https://docs.ende.sh/runtime/getting_started/coming_from_deno/)). Dlatego jeden kod obsługuje oba środowiska, a spis jest wspólny.

Ende nie ma modułów `node:`. Potrzebuje więc ustawienia `loader = "loader without node"`.

## Czytaj dalej

- [Co bierzemy z Deno i Ende](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende)
- [Co musi zawierać WASM](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM)
- [WinterTC](https://wintertc.org/): grupa, która uzgadnia wspólne funkcje środowisk serwerowych
