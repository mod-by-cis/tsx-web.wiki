**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Repository)

Kod TSX-WEB: <https://github.com/mod-by-cis/tsx-web>. Ta strona jest dla osoby, która chce rozwijać **sam framework**. Do zrobienia własnej strony repozytorium nie jest potrzebne, wystarczy [Nowy projekt](https://github.com/mod-by-cis/tsx-web/wiki/Nowy-projekt).

## Pobranie

```sh
git clone https://github.com/mod-by-cis/tsx-web.git
cd tsx-web
git config core.hooksPath .githooks
```

Ostatnie polecenie wykonujesz raz. Włącza strażnika.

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
| `mod.ts` | wejście paczki: `start` i polecenia |
| `core/engine/` | silnik: serwer, strony, wyspy, loadery, ustawienia |
| `core/addons/` | Tec i Tex |
| `core/common/` | drobne części wspólne |
| `widget/` | Title i Table |
| `cli/` | polecenia `init`, `list`, `stop` |
| `templates/` | pliki, które `init` kopiuje do projektu |
| `types/` | [definicje typów](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów) |
| `book/` | ta dokumentacja, osobne repozytorium |

Nazwy w `core/engine/` zaczynają się od tematu: `server-`, `page-`, `client-`, `loader-`, `config-`, `paths-`, `addons-`, `preact-`. W spisie plików rzeczy z jednego tematu stoją więc obok siebie.

## Dokumentacja w `book/`

Wiki na GitHubie to osobne repozytorium Git. Można je mieć na dysku obok kodu:

```sh
git clone https://github.com/mod-by-cis/tsx-web.wiki.git book
```

Folder `book/` jest w `.gitignore`, więc oba repozytoria sobie nie przeszkadzają. VS Code pokazuje je jako dwa osobne.

## Sprawdzenie przed wysłaniem

```sh
deno fmt --check
deno lint
deno check mod.ts
deno publish --dry-run
```

Ostatnie polecenie sprawdza paczkę tak, jak zrobi to JSR, ale niczego nie publikuje.

## Próba na prawdziwym projekcie

Zmiany w kodzie zobaczysz w projekcie utworzonym z dysku:

```sh
deno run -A mod.ts init ../proba
```

W jego `deno.json` jest `links`, więc projekt bierze paczkę z Twojego folderu. Uruchom serwer jeszcze raz i masz nową wersję.

## Dwa pliki dla Gita

- **`.gitignore`**: czego nie zapisywać, np. `dist/`. Czytają go także `deno fmt`, `deno lint` i `deno publish`.
- **`.gitattributes`**: jak traktować niektóre pliki. Długie pliki z `types/` GitHub zwija w porównaniach i nie liczy ich do statystyk języków.

## Licencja

Kod jest na licencji [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/):

- możesz go używać wszędzie, także w zamkniętych i płatnych stronach
- Twoja strona zostaje Twoja, licencja jej nie obejmuje
- jeśli zmienisz **pliki TSX-WEB** i rozdajesz je dalej, ich nowy kod musi być też na MPL-2.0

Pytania i odpowiedzi: [MPL 2.0 FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/).

## Czytaj dalej

- [Publikacja w JSR](https://github.com/mod-by-cis/tsx-web/wiki/Publikacja-w-JSR)
- [Cele](https://github.com/mod-by-cis/tsx-web/wiki/Cele)
