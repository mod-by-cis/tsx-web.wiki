**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-WASM-must-contain)

Wnioski ze [spisu](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende): z czego ma się składać własne środowisko TSX-WEB, co jest gotowe, a czego brakuje.

## Trzy warstwy

| Warstwa | Za co odpowiada | Skąd ją wziąć |
| --- | --- | --- |
| 1. system | pliki, sieć, zmienne, zegar | standard [WASI](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI) |
| 2. moduły | znaleźć plik, pobrać, zamienić TSX na JavaScript | własny kod w Rust i [loader](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader) |
| 3. silnik JavaScriptu | wykonać strony i komponenty na serwerze | gotowy silnik, nie piszemy własnego |

## Warstwa 1: prawie wszystko jest

Do pokazania strony wystarczy z WASI 0.3:

- `wasi:filesystem`: `open-at`, `read-via-stream`, `read-directory`, `stat-at`
- `wasi:cli`: `get-arguments`, `get-environment`, `stdout`
- `wasi:http`: odbieranie zapytań, a do pobierania paczek `client`
- `wasi:clocks` i `wasi:random`: czas i liczby losowe

**Czego w WASI nie ma**, a dziś tego używamy:

| Brak | Do czego było | Co z tym zrobić |
| --- | --- | --- |
| uruchamianie programów | TypeScript 7 | zniknie z własnym loaderem |
| numer procesu, zatrzymywanie | `list`, `stop` | gospodarz albo polecenie „zakończ” w serwerze |
| blokady plików | spis serwerów | gospodarz albo pytanie portu, czy odpowiada |
| śledzenie zmian plików | `czytaj-pisz` | sprawdzanie dat co chwilę albo gospodarz |
| nazwa systemu | ścieżki Windows | WASI ma jeden zapis ścieżek, z `/` |
| ustawianie zmiennych | port dla `deno serve` | niepotrzebne, port otworzymy sami |
| folder tymczasowy | pliki dla TypeScriptu 7 | zniknie z własnym loaderem |

Żaden z tych braków nie blokuje pokazania strony.

## Warstwa 2: do napisania

- mapa importów z `deno.json`
- pobieranie z JSR i `https://` oraz pamięć na dysku
- zamiana TS i TSX na JavaScript
- CSS i inne pliki jako tekst

## Warstwa 3: silnik JavaScriptu

Strona w TSX to program. Żeby powstał z niej HTML, ktoś musi ten program **wykonać**. Deno i Ende mają w sobie silnik V8, ten sam co Chrome. Same funkcje systemowe z warstwy 1 go nie zastąpią.

Silniki, które wchodzą w grę:

| Silnik | Język | Co warto wiedzieć |
| --- | --- | --- |
| [StarlingMonkey](https://github.com/bytecodealliance/StarlingMonkey) | C++ | SpiderMonkey z Firefoksa przygotowany dla WASM i WASI; ma `fetch`, `URL`, `Request`, `Response` |
| [QuickJS](https://bellard.org/quickjs/) | C | mały, łatwy do wbudowania |
| [Boa](https://boajs.dev/) | Rust | cały w Rust; sam silnik, Web API trzeba dodać |
| [V8](https://v8.dev/) | C++ | najszybszy, ale dla zwykłego programu, nie dla WASM |

## Trzy możliwe drogi

1. **WASM tylko dla loadera.** JavaScript wykonuje dalej Deno albo Ende. To [cel 1](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader).
2. **Własny program gospodarza w Rust** z silnikiem JavaScriptu w środku. Pełna szybkość i dostęp do systemu, ale osobny plik dla każdego systemu.
3. **Wszystko w WASM**, razem z silnikiem. Jeden plik dla wszystkich systemów, uruchamiany przez [Wasmtime](https://wasmtime.dev/) albo inny program z WASI. JavaScript działa wtedy wolniej, bo silnik w WASM nie może w zwykły sposób tworzyć kodu maszynowego w locie (JIT).

Druga i trzecia droga mają wspólną warstwę 2, więc praca nad loaderem przyda się w obu.

## Najkrótsza próba

Zanim powstanie całość, można sprawdzić sam pomysł:

1. jedna strona TSX, już zamieniona na JavaScript
2. silnik JavaScriptu w WASM
3. odpowiedź HTML na jedno zapytanie

Hono, którego używa silnik, ma taki przykład: [Hono w WebAssembly z WASI](https://hono.dev/docs/getting-started/webassembly-wasi). Jego narzędzia do budowania korzystają z npm, więc służy jako wzór, a nie jako gotowe rozwiązanie.

## Czytaj dalej

- [Czym jest WebAssembly](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WebAssembly)
- [Czym jest WASI](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI)
- [JavaScript w WebAssembly: opis Bytecode Alliance](https://bytecodealliance.org/articles/making-javascript-run-fast-on-webassembly)
