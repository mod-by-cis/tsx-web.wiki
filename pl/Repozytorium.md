**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Repository)

Kod 🌐️TSX-WEB: <https://github.com/mod-by-cis/tsx-web>. Ta strona jest dla osoby, która chce rozwijać **sam framework**. Do zrobienia własnej strony repozytorium nie jest potrzebne, wystarczy [Nowy projekt](https://github.com/mod-by-cis/tsx-web/wiki/Nowy-projekt).

## Pobranie

```sh
git clone --recurse-submodules https://github.com/mod-by-cis/tsx-web.git
cd tsx-web
git config core.hooksPath .githooks
```

`--recurse-submodules` pobiera od razu [przykładowy projekt](#przykładowy-projekt-demosstarter). Ostatnie polecenie wykonujesz raz. Włącza strażnika.

## Strażnik przed commitem

Plik `.githooks/pre-commit` Git uruchamia sam, zanim zapisze commit. Strażnik sprawdza dwie rzeczy:

1. `deno fmt --check`: czy pliki są równo sformatowane
2. `deno lint`: czy w kodzie nie ma typowych błędów

Gdy coś się nie zgadza, commit nie powstaje, a komunikat mówi, co zrobić. Format poprawisz poleceniem `deno fmt`.

Git celowo nie włącza takich plików sam, bo po sklonowaniu cudzego repozytorium uruchamiałby się cudzy program. Dlatego trzeba to raz potwierdzić przez `git config`. Więcej: [Git Hooks](https://git-scm.com/docs/githooks).

Wyjątkowe pominięcie: `git commit --no-verify`.

## Co gdzie leży

| Miejsce | Co zawiera |
| --- | --- |
| `mod.ts` | wejście paczki: łączy `core/`, `infra/deno/`, `elements/` i `controls/`, eksportuje `start` i uruchamia polecenia |
| `core/` | silnik niezależny od `Deno.*` |
| `infra/` | środowiska uruchomieniowe: `deno/` działa, `ende/` i `rust/` są na razie puste |
| `elements/` | gotowe elementy w dwóch grupach: `universal/` i `hydration/` |
| `controls/` | [kontrole widoku](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku) 2D (`d2/`) i 3D (`d3/`) |
| `mapping/` | spis bibliotek z esm.sh: wersja, wiersze `imports`, punkty wejścia |
| `templates/` | pliki, które kopiują `init` i `new`; `templates/types/` trafia do projektów jako `types/` |
| `types/` | [definicje typów](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów) dla edytora w samym repozytorium |
| `demos/` | przykładowe projekty jako submoduły Git |
| `scripts/` | skrypty robocze i wydaniowe |
| `tests/` | testy |
| `trash/` | odłożone pliki; Git, `deno fmt` i `deno lint` je pomijają |
| `.github/` | GitHub Actions: publikacja w JSR i gałąź `dist` |

Do JSR nie trafiają `demos/`, `scripts/`, `.github/`, `.githooks/`, `.vscode/` ani pliki robocze: `CLAUDE.md`, `roadmap.md`, `todo.md`, `next.txt` (pole `publish.exclude` w `deno.jsonc`).

Foldery są podzielone według tego, **czym się coś zajmuje**, a nie na przeglądarkę i serwer.

### W `core/`

| Folder | Czym się zajmuje |
| --- | --- |
| `server/` | uruchamia serwer, wczytuje strony, podaje obrazy, czcionki i style |
| `routes/` | nawigacja, kotwice, ramy `_layout.tsx`, stan `_state.ts`, strona 404, `/__parts` |
| `page/` | szkielet strony, style, motyw, ożywianie, stan |
| `pipes/` | `Tec` i `Tex` |
| `config/` | czyta `ConfigTSXWEB.toml` i `deno.jsonc`, porównuje biblioteki ze spisem |
| `paths/` | gdzie leży projekt, a gdzie paczka; obsługa plików |
| `preact/` | Preact podany przez projekt |

### W `infra/deno/`

| Folder | Czym się zajmuje |
| --- | --- |
| `core/` | parser poleceń, poradniki i menu w terminalu (`--ui`) |
| `config/` | spis poleceń, flag i komunikatów w dwóch językach |
| `jobs/` | same polecenia: `init`, `new`, `routes`, `doctor`, `libs`, `outdated`, `fix-types`, `check-remap`, `fix-remap`, `list`, `stop`, eksport do `dist/` |
| `syntax/` | loadery: zamiana TypeScriptu i TSX na JavaScript |

`core/` nie bierze niczego z `elements/` ani z poleceń w `infra/deno/`. Łączy je `mod.ts`.

## Przykładowy projekt: `demos/starter`

`demos/starter/` to submoduł Git: osobne repozytorium [tsx-web-demo-starter](https://github.com/mod-by-cis/tsx-web-demo-starter), gałąź `main`. Lista submodułów jest w `.gitmodules`. Opis stron startera: [Przykładowy projekt (starter)](https://github.com/mod-by-cis/tsx-web/wiki/Przykładowy-projekt-starter).

Jego `deno.jsonc` ma `"links": ["../.."]`, więc używa paczki z repozytorium 🌐️TSX-WEB, a nie z JSR. Zmiany w paczce widać w nim od razu.

Zmiana w starterze to dwa commity:

1. w `demos/starter/`: commit i `git push`
2. w głównym repozytorium: `git add demos/starter` i commit; ten commit zapisuje wskaźnik na commit startera

Repozytorium sklonowane bez `--recurse-submodules` dostanie starter poleceniem `git submodule update --init`.

## Dokumentacja

Wiki na GitHubie to osobne repozytorium Git:

```sh
git clone https://github.com/mod-by-cis/tsx-web.wiki.git
```

## Gałąź `dist`

Gałąź `dist` nie ma wspólnej historii z `main`. Trafiają do niej wyniki niektórych skryptów, np. pliki zbiorcze, żeby nie zaśmiecać głównej gałęzi. Z niej korzysta adres `https://esm.sh/gh/mod-by-cis/tsx-web@dist`.

## Sprawdzenie przed wysłaniem

```sh
deno fmt --check
deno lint
deno check mod.ts
deno publish --dry-run
```

Ostatnie polecenie sprawdza paczkę tak, jak zrobi to JSR, ale niczego nie publikuje.

## Próba na prawdziwym projekcie

Zmiany w kodzie zobaczysz w starterze albo w projekcie utworzonym z dysku:

```sh
deno run -A mod.ts init "Próba" --repo ../proba
```

W jego `deno.jsonc` jest `links`, więc projekt bierze paczkę z Twojego folderu. Uruchom serwer jeszcze raz i masz nową wersję. `deno task x -v` pokazuje, skąd projekt wziął paczkę.

## Dwa pliki dla Gita

- **`.gitignore`**: czego nie zapisywać, np. `dist/` i `trash/`. Czytają go także `deno fmt`, `deno lint` i `deno publish`.
- **`.gitattributes`**: jak traktować niektóre pliki. Długie pliki z `types/` GitHub zwija w porównaniach i nie liczy ich do statystyk języków.

## Licencja

Kod jest na licencji [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/):

- możesz go używać wszędzie, także w zamkniętych i płatnych stronach
- Twoja strona zostaje Twoja, licencja jej nie obejmuje
- jeśli zmienisz **pliki 🌐️TSX-WEB** i rozdajesz je dalej, ich nowy kod musi być też na MPL-2.0

Pytania i odpowiedzi: [MPL 2.0 FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/).

## Czytaj dalej

- [Publikacja w JSR](https://github.com/mod-by-cis/tsx-web/wiki/Publikacja-w-JSR)
- [Cele](https://github.com/mod-by-cis/tsx-web/wiki/Cele)
