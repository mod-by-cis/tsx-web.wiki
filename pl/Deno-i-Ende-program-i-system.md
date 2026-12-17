**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-program-and-system)

Co TSX-WEB chce wiedzieć o sobie i o komputerze oraz jakie programy uruchamia. Część spisu [Co bierzemy z Deno i Ende](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende).

## Uruchomienie i ustawienia

| Funkcja | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| `args` ([Deno](https://docs.deno.com/api/deno/~/Deno.args), [Ende](https://docs.ende.sh/api/ende/~/Ende.args)) | polecenia `init`, `list`, `stop`, `ghpages` | **strona** | `get-arguments` |
| `env.get` (`env` ([Deno](https://docs.deno.com/api/deno/~/Deno.env), [Ende](https://docs.ende.sh/api/ende/~/Ende.env))) | zmienne, np. `PRZELADUJ` i `BAZA` | **strona** | `get-environment` |
| `env.set` (`env` ([Deno](https://docs.deno.com/api/deno/~/Deno.env), [Ende](https://docs.ende.sh/api/ende/~/Ende.env))) | przekazanie wolnego portu do `deno serve` | testy | nie ma |
| `cwd` ([Deno](https://docs.deno.com/api/deno/~/Deno.cwd), [Ende](https://docs.ende.sh/api/ende/~/Ende.cwd)) | folder, w którym uruchomiono polecenie | init, spis | `get-initial-cwd` |
| `exit` ([Deno](https://docs.deno.com/api/deno/~/Deno.exit), [Ende](https://docs.ende.sh/api/ende/~/Ende.exit)) | koniec programu z kodem 0 albo 1 | eksport, init, spis | `exit-with-code` |
| [`prompt`](https://docs.deno.com/api/web/~/prompt) | pytania w `init` | init | `stdin` i `stdout` |

`env.set` to sposób na rozmowę z `deno serve`, który sam otwiera port. Własne środowisko otworzy port samo, więc ta funkcja przestanie być potrzebna.

## System i procesor

| Funkcja | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| `build.os` (`build` ([Deno](https://docs.deno.com/api/deno/~/Deno.build), [Ende](https://docs.ende.sh/api/ende/~/Ende.build))) | ścieżki z `\` w Windows, folder spisu | spis, init | nie ma |
| `build.arch` (`build` ([Deno](https://docs.deno.com/api/deno/~/Deno.build), [Ende](https://docs.ende.sh/api/ende/~/Ende.build))) | wybór właściwego `tsc` | tsc | nie ma |

WASI celowo nie mówi, jaki to system: program ma działać wszędzie tak samo.

## Inne programy

| Funkcja | Do czego | Kiedy | W WASI |
| --- | --- | --- | --- |
| `Command` ([Deno](https://docs.deno.com/api/deno/~/Deno.Command), [Ende](https://docs.ende.sh/api/ende/~/Ende.Command)) | uruchomienie TypeScriptu 7 | tsc | **nie ma** |
| `pid` ([Deno](https://docs.deno.com/api/deno/~/Deno.pid), [Ende](https://docs.ende.sh/api/ende/~/Ende.pid)) | numer własnego procesu | spis | **nie ma** |
| `kill` ([Deno](https://docs.deno.com/api/deno/~/Deno.kill), [Ende](https://docs.ende.sh/api/ende/~/Ende.kill)) | zatrzymanie serwera przez `stop` | spis | **nie ma** |

Program w WASI nie może uruchamiać ani zatrzymywać innych programów. Dla nas to nie przeszkoda:

- `Command` zniknie razem z osobnym programem TypeScriptu
- `list` i `stop` może obsłużyć mały program gospodarza, który uruchamia nasz WASM, albo sam serwer może przyjmować polecenie „zakończ”

## Skąd te dane płyną

```
gospodarz (np. Wasmtime)  →  argumenty, zmienne, foldery  →  nasz WASM
```

Gospodarz decyduje, co program dostanie. Bez jego zgody WASM nie zobaczy ani jednej zmiennej i ani jednego pliku.

## Czytaj dalej

- [Wiersz poleceń w WASI: pliki `.wit`](https://github.com/WebAssembly/WASI/tree/main/proposals/cli/wit)
- [Następna część: serwer i sieć](https://github.com/mod-by-cis/tsx-web/wiki/Deno-i-Ende-serwer-i-sieć)
