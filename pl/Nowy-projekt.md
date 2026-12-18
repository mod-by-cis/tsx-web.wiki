**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/New-project)

Nowy projekt tworzysz jednym poleceniem. `init` zadaje dziesięć pytań, zapisuje pliki i od razu możesz uruchomić stronę.

## Co musisz mieć

- **Deno** w wersji 2: <https://docs.deno.com/runtime/getting_started/installation/>
- opcjonalnie **VS Code** i rozszerzenie TypeScript 7: [Edytor VS Code](https://github.com/mod-by-cis/tsx-web/wiki/Edytor-VS-Code)

Node i npm nie są potrzebne.

## Polecenie

```sh
deno run -A --reload jsr:@cis/tsx-web@0.1.0-rc.1 init nazwa-projektu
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

## Dziesięć pytań

Każde pytanie jest po angielsku i po polsku. `Enter` wybiera wartość domyślną. Litera `t` znaczy `[t]rue` i `[t]ak`, litera `n` znaczy `[n]o` i `[n]ie`.

| Pytanie | Co ustawia |
| --- | --- |
| Tytuł strony | `title` w `ConfigTSXWEB.toml`; domyślnie nazwa folderu |
| Kod języka strony | `lang`, np. `pl`, `en-GB` |
| Całkowicie bez Node i npm? | domyślnie „tak”: `loader` bez Node (zobacz [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader)) i `"nodeModulesDir": "none"` w `deno.json` |
| Dodać `.vscode/extensions.json`? | polecane rozszerzenie TypeScript 7; przy „bez Node” domyślnie „tak” |
| Dodać `types/`? | [definicje typów](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów) i `tsconfig.json` dla edytora |
| Zainicjować repozytorium Git? | domyślnie „tak”: `git init`, chyba że folder już jest w repozytorium |
| Dodać `.gitattributes`? | domyślnie „tak”: pliki tworzone przez programy i końce wierszy strażnika |
| Dodać `.gitignore`? | domyślnie „tak”: `dist/`, `__to_delete/`, pliki robocze Deno, `node_modules/` |
| Dodać `.githooks/`? | domyślnie „tak”: strażnik przed commitem: `deno fmt`, `deno lint`, a bez Node także zakaz `npm:` i `node:` |
| Trzymać kopie modułów w `vendor/`? | domyślnie „nie”: `"vendor": true` w `deno.json` |

`init` wpisuje do `deno.json` także styl `deno fmt`, w którym są napisane jego pliki. Dzięki temu strażnik nie odrzuci ich przy pierwszym commicie. Gdy projekt jest głównym folderem repozytorium, `init` od razu włącza strażnika: `git config core.hooksPath .githooks`.

O kolorowanie kodu ([Tec](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec)) i wzory ([Tex](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex)) `init` nie pyta. Każdy projekt ma je od razu.

Bez terminala, na przykład w automacie, `init` nie pyta i bierze wartości domyślne.

## Co powstaje

```
nazwa-projektu/
  deno.json                polecenia i adresy bibliotek
  ConfigTSXWEB.toml        ustawienia strony
  start.ts                 plik startowy
  web/
    routes/index.tsx       pierwsza strona, adres /
    assets/styles.css      style całej strony
  .vscode/extensions.json  jeśli wybrano
  tsconfig.json            jeśli wybrano types/
  types/                   jeśli wybrano
  .gitattributes           jeśli wybrano
  .gitignore               jeśli wybrano
  .githooks/pre-commit     jeśli wybrano
  .git/                    jeśli wybrano git init
```

Co jeszcze rozpoznaje silnik: [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu).

Samego TSX-WEB w projekcie nie ma. Framework zostaje w paczce, więc nową wersję dostajesz, zmieniając jeden numer w `deno.json`.

## Uruchomienie

```sh
cd nazwa-projektu
deno task dev
```

Serwer wypisze adres, zwykle `http://localhost:8000/`. Zmień tekst w `web/routes/index.tsx`, zapisz plik, a strona sama się przeładuje. Reszta poleceń: [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia).

## Dodanie do istniejącego projektu

Wejdź do folderu projektu i uruchom `init` bez nazwy:

```sh
deno run -A --reload jsr:@cis/tsx-web@0.1.0-rc.1 init
```

`init` **niczego nie nadpisuje**:

- pliki, które już są, zostawia bez zmian i mówi o tym: `= unchanged / już jest, bez zmian`
- do istniejącego `deno.json` nic nie wpisuje, tylko wypisuje brakujące linie do skopiowania

## Co jest w `deno.json`

- `tasks`: polecenia `start`, `dev` i `ghpages`
- `imports`: skąd brać TSX-WEB, Preact i dodatki; to [mapa importów](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować)
- `compilerOptions`: jak czytać [TSX](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX)

## Czytaj dalej

- [Pierwsza strona krok po kroku](https://github.com/mod-by-cis/tsx-web/wiki/Pierwsza-strona)
- [Plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy)
- [Ustawienia ConfigTSXWEB](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB)
- [Co można importować](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować)
