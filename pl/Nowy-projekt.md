**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/New-project)

Nowy projekt tworzysz jednym poleceniem. `init` zadaje siedem pytań, zapisuje pliki i od razu możesz uruchomić stronę.

## Co musisz mieć

- **Deno** w wersji 2: <https://docs.deno.com/runtime/getting_started/installation/>
- opcjonalnie **VS Code** i rozszerzenie TypeScript 7: [Edytor VS Code](https://github.com/mod-by-cis/tsx-web/wiki/Edytor-VS-Code)

Node i npm nie są potrzebne.

## Polecenie

```sh
deno run -A --reload jsr:@cis/tsx-web init nazwa-projektu
```

- `deno run` uruchamia program.
- `-A` daje mu wszystkie uprawnienia. `init` musi czytać i zapisywać pliki.
- `--reload` pobiera najnowszą wersję zamiast tej z pamięci podręcznej.
- `jsr:@cis/tsx-web` to adres paczki w [JSR](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JSR).
- `nazwa-projektu` to nazwa nowego folderu.

Dopóki paczki nie ma w JSR, uruchamiasz `init` z dysku:

```sh
deno run -A tsx-web/mod.ts init nazwa-projektu
```

Wtedy `init` dopisuje do `deno.json` pole `links` ze ścieżką do tego folderu. Deno bierze paczkę z dysku, a nie z JSR.

## Siedem pytań

Każde pytanie jest po angielsku i po polsku. `Enter` wybiera wartość domyślną. Litera `t` znaczy `[t]rue` i `[t]ak`, litera `n` znaczy `[n]o` i `[n]ie`.

| Pytanie | Co ustawia |
| --- | --- |
| Tytuł strony | `tytul` w `ConfigTSXWEB.toml`; domyślnie nazwa folderu |
| Kod języka strony | `jezyk`, np. `pl`, `en-GB` |
| Całkowicie bez Node? | `loader`: zobacz [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader) |
| Dodać `.vscode/extensions.json`? | polecane rozszerzenie TypeScript 7; przy „bez Node” domyślnie „tak” |
| Dodać Tec? | kolorowanie kodu: [Kod (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) |
| Dodać Tex? | wzory matematyczne: [Wzory (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex) |
| Dodać `types/`? | [definicje typów](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów) i `tsconfig.json` dla edytora |

Bez terminala, na przykład w automacie, `init` nie pyta i bierze wartości domyślne.

## Co powstaje

```
nazwa-projektu/
  deno.json                polecenia i adresy bibliotek
  ConfigTSXWEB.toml        ustawienia strony
  start.ts                 plik startowy
  site/
    routes/index.tsx       pierwsza strona, adres /
    assets/styles.css      style całej strony
  .vscode/extensions.json  jeśli wybrano
  tsconfig.json            jeśli wybrano types/
  types/                   jeśli wybrano
```

Samego TSX-WEB w projekcie nie ma. Framework zostaje w paczce, więc nową wersję dostajesz, zmieniając jeden numer w `deno.json`.

## Uruchomienie

```sh
cd nazwa-projektu
deno task czytaj-pisz
```

Serwer wypisze adres, zwykle `http://localhost:8000/`. Zmień tekst w `site/routes/index.tsx`, zapisz plik, a strona sama się przeładuje. Reszta poleceń: [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia).

## Dodanie do istniejącego projektu

Wejdź do folderu projektu i uruchom `init` bez nazwy:

```sh
deno run -A --reload jsr:@cis/tsx-web init
```

`init` **niczego nie nadpisuje**:

- pliki, które już są, zostawia bez zmian i mówi o tym: `= unchanged / już jest, bez zmian`
- do istniejącego `deno.json` nic nie wpisuje, tylko wypisuje brakujące linie do skopiowania

## Co jest w `deno.json`

- `tasks`: polecenia `czytaj`, `czytaj-pisz` i `ghpages`
- `imports`: skąd brać TSX-WEB, Preact i dodatki; to [mapa importów](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować)
- `compilerOptions`: jak czytać [TSX](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX)

## Czytaj dalej

- [Plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy)
- [Ustawienia ConfigTSXWEB](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB)
- [Co można importować](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować)
