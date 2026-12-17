**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-we-take-from-Deno-and-Ende)

To spis wszystkiego, co TSX-WEB bierze ze środowiska. Powstał z kodu silnika. Służy jednemu: **wiedzieć, co musi umieć nasz WASM**, żeby zastąpić Deno i Ende.

Nie ma tu Preacta ani innych bibliotek. One są zwykłym JavaScriptem i przejdą do nowego środowiska bez zmian.

## Cztery części

1. [Pliki](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-pliki): czytanie i zapisywanie na dysku
2. [Program i system](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-program-i-system): argumenty, zmienne, procesy
3. [Serwer i sieć](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-serwer-i-sieć): odbieranie zapytań, port, pobieranie
4. [Wczytywanie modułów](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-wczytywanie-modułów): uruchamianie plików `.ts` i `.tsx`, importy

## Jak czytać tabele

Kolumna **Kiedy** mówi, do czego rzecz jest potrzebna:

| Słowo | Znaczenie |
| --- | --- |
| **strona** | bez tego nie pokaże się żadna strona |
| testy | przeładowanie i wolny port w `czytaj-pisz` |
| eksport | `ghpages` |
| init | tworzenie projektu |
| spis | `list` i `stop` |
| tsc | tylko loader z TypeScriptem 7; zniknie z własnym loaderem |

Kolumna **W WASI** mówi, czy WebAssembly ma na to gotowy standard: [Czym jest WASI](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI). Nazwy sprawdzone w plikach [WASI 0.3](https://github.com/WebAssembly/WASI/tree/main/proposals).

Przy każdej funkcji są linki do jej opisu w dokumentacji Deno i Ende.

## Najkrócej: co jest potrzebne, żeby pokazać stronę

- odczytać plik, wypisać zawartość folderu, sprawdzić, czy plik istnieje
- odczytać argumenty i zmienne środowiskowe
- odebrać zapytanie HTTP i odesłać odpowiedź
- wczytać i wykonać pliki `.tsx`

Pierwsze trzy punkty ma WASI. Czwarty wymaga **silnika JavaScriptu** i to jest największa część pracy: [Co musi zawierać WASM](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM).

## Jak utrzymać spis

Kto dodaje do silnika nowe wywołanie `Deno.…`, dopisuje je też tutaj. Wszystkie wywołania wypisze:

```sh
git grep -nE "Deno\.[a-zA-Z]+" -- "*.ts" "*.tsx" ":!types"
```
