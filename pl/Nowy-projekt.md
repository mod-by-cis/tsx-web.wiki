**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/New-project)

Nowy projekt tworzysz jednym poleceniem: `init`. Zapisuje pliki i od razu możesz uruchomić stronę.

## Co musisz mieć

- **Deno** w wersji 2: <https://docs.deno.com/runtime/getting_started/installation/>
- **TypeScript 7**, bo domyślny loader go używa: rozszerzenie VS Code albo program `tsgo`, zobacz [Edytor VS Code](https://github.com/mod-by-cis/tsx-web/wiki/Edytor-VS-Code)

Node i npm nie są potrzebne.

## Z menu

```sh
deno run -A jsr:@cis/tsx-web --ui --lang pl
```

- `deno run` uruchamia program.
- `-A` daje mu wszystkie uprawnienia. `init` musi czytać i zapisywać pliki.
- `jsr:@cis/tsx-web` to adres paczki w [JSR](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JSR).
- `--ui` otwiera menu w terminalu. Wybierasz w nim polecenie, np. `init`, a potem jego opcje.
- `--lang pl` to język menu i komunikatów. Bez `--lang` menu najpierw pyta o język.

Od razu do `init`, bez wybierania polecenia:

```sh
deno run -A jsr:@cis/tsx-web --ui --lang pl init
```

Po nowym wydaniu paczki dopisz `--reload`. Deno pobierze wtedy najnowszą wersję zamiast tej z pamięci podręcznej.

## Z flagami

```sh
deno run -A jsr:@cis/tsx-web init "Moja strona" --repo moja-strona --page-lang pl
```

| Część | Co ustawia |
| --- | --- |
| `"Moja strona"` | nazwa strony głównej: `title` w `ConfigTSXWEB.toml` |
| `--repo <nazwa>` | nowy folder projektu; bez tej flagi `init` pisze w bieżącym folderze |
| `--page-lang <kod>` | `lang` strony, np. `pl`, `en-GB`; domyślnie `en-GB` |
| `--no-tip-vscode` | bez `.vscode/extensions.json` i `.vscode/settings.json` |
| `--no-types` | bez [definicji typów](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów) i `tsconfig.json` |
| `--no-git` | bez `git init` |
| `--no-git-attr` | bez `.gitattributes` |
| `--no-git-ignore` | bez `.gitignore` |
| `--no-git-hook-pre-commit` | bez `.githooks/pre-commit` |
| `--keep-vendor` | kopie pobranych modułów w `vendor/` (`"vendor": true` w `deno.jsonc`) |

Flaga `--dry-run` tylko wypisuje, co `init` by zrobił. Pomoc do samego `init`: `deno run -A jsr:@cis/tsx-web init --help --lang pl`.

O kolorowanie kodu ([Tec](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec)), wzory ([Tex](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex)) i three.js `init` nie pyta. Każdy projekt ma je od razu.

## Z dysku

Paczkę możesz uruchomić z folderu na dysku zamiast z JSR:

```sh
deno run -A ../tsx-web/mod.ts init "Próba" --repo proba
```

Wtedy `init` dopisuje do `deno.jsonc` pole `links` ze ścieżką do tego folderu. Deno bierze paczkę z dysku, a nie z JSR.

## Co powstaje

```
moja-strona/
  deno.jsonc               polecenia, skróty i adresy bibliotek
  ConfigTSXWEB.toml        ustawienia strony
  start.ts                 plik startowy
  web/
    routes/index.tsx       pierwsza strona, adres /
    assets/styles.css      style całej strony
  .vscode/extensions.json  polecane rozszerzenia
  .vscode/settings.json    formatowanie i TypeScript 7 w edytorze
  tsconfig.json            dla edytora, razem z types/
  types/                   definicje typów
  .gitattributes
  .gitignore               trash/, dist/, .deno/, node_modules/ i inne
  .githooks/pre-commit     strażnik przed commitem
  .git/                    git init, chyba że folder już jest w repozytorium
```

Pliki od `.vscode/` w dół można wyłączyć flagami. Co jeszcze rozpoznaje silnik: [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu).

`init` wpisuje do `deno.jsonc` także styl `deno fmt`, w którym są napisane jego pliki. Dzięki temu strażnik nie odrzuci ich przy pierwszym commicie. Gdy projekt jest głównym folderem repozytorium, `init` od razu włącza strażnika: `git config core.hooksPath .githooks`. Strażnik sprawdza `deno fmt` i `deno lint` oraz zakazuje `npm:` i `node:`.

Samego 🌐️TSX-WEB w projekcie nie ma. Framework zostaje w paczce, więc nową wersję dostajesz, zmieniając numer w `deno.jsonc`.

## Uruchomienie

```sh
cd moja-strona
deno task dev
```

Serwer wypisze adres, zwykle `http://localhost:8000/`. Zmień tekst w `web/routes/index.tsx`, zapisz plik, a strona sama się przeładuje. Reszta poleceń: [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia).

## Dodanie do istniejącego projektu

Wejdź do folderu projektu i uruchom `init` bez `--repo`. `init` **niczego nie nadpisuje**:

- pliki, które już są, zostawia bez zmian i mówi o tym: `= bez zmian`
- do istniejącego `deno.json` albo `deno.jsonc` nic nie wpisuje, tylko wypisuje brakujące linie do skopiowania

## Co jest w `deno.jsonc`

- `tasks`: polecenia `start`, `dev`, `ghpages` i `x`
- `imports`: skąd brać 🌐️TSX-WEB, skróty `@u/`, `@h/`, `@p/`, `@c/`, Preact i dodatki; to [mapa importów](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować)
- `compilerOptions`: jak czytać [TSX](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX)
- `fmt`: styl `deno fmt`

`deno task x` to polecenia paczki w wersji z tego projektu, np. `deno task x doctor` albo `deno task x --ui`.

## Przykładowy projekt

Gotowy projekt z kilkoma stronami jest w repozytorium [tsx-web-demo-starter](https://github.com/mod-by-cis/tsx-web-demo-starter). Opis jego stron: [Przykładowy projekt (starter)](https://github.com/mod-by-cis/tsx-web/wiki/Przykładowy-projekt-starter). W repozytorium 🌐️TSX-WEB leży jako submoduł w `demos/starter/`: [Praca nad 🌐️TSX-WEB](https://github.com/mod-by-cis/tsx-web/wiki/Repozytorium#przykładowy-projekt-demosstarter).

## Czytaj dalej

- [Pierwsza strona krok po kroku](https://github.com/mod-by-cis/tsx-web/wiki/Pierwsza-strona)
- [Plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy)
- [Ustawienia ConfigTSXWEB](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB)
- [Co można importować](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować)
