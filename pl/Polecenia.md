**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Commands)

Są dwa rodzaje poleceń. Pierwsze uruchamiasz **w projekcie** przez `deno task`. Drugie należą do **samej paczki** i działają z każdego folderu.

## W projekcie

| Polecenie | Kiedy | Co robi |
| --- | --- | --- |
| `deno task dev` | piszesz stronę | serwer testowy, przeładowuje stronę po zapisaniu pliku |
| `deno task start` | pokazujesz stronę | serwer pod stałym adresem |
| `deno task ghpages` | publikujesz pliki | zapisuje gotową stronę w `dist/` |

### `dev`: do pracy

Serwer pilnuje całego projektu poza `dist/`, `trash/` i `.git/`. Po zmianie uruchamia się od nowa, a otwarta strona sama się przeładowuje.

Błędy widać na stronie, a nie tylko w terminalu:

- błąd przy starcie (np. zły `guide.pos`): serwer zostaje włączony i na każdy adres pokazuje stronę błędu z komunikatem i śladem stosu; po zapisaniu poprawki wraca sama
- błąd przy rysowaniu strony: ta sama strona błędu z adresem zamiast gołego „500”
- błąd ożywiania w przeglądarce: czerwony panel w prawym dolnym rogu
- ostrzeżenia z [`[dev] warn-only`](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#dev): żółty pasek na górze strony

Pod adresem `/__parts` jest lista wszystkich części, których używają strony: rodzaj, plik, strony, CSS i podgląd z eksportu `preview` ([Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu)). Ta strona istnieje tylko w `dev`.

Gdy port 8000 jest zajęty, bierze następny wolny i mówi o tym. Po zapisaniu pliku zostaje pod tym samym adresem.

### `start`: stały adres

Port jest ustalony z góry, domyślnie 8000. Gdy jest zajęty, serwer się **nie** uruchomi i pokaże błąd. Tak ma być: strona pod stałym adresem nie może po cichu przenieść się gdzie indziej.

Inny port wpisujesz w `deno.jsonc`:

```json
"start": "deno serve -A --port=80 start.ts"
```

Więcej opcji: [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/).

### `ghpages`: zwykłe pliki

Zapisuje całą stronę w folderze `dist/` jako HTML, CSS i JavaScript. Taki folder można położyć na [GitHub Pages](https://docs.github.com/en/pages) albo na dowolnym serwerze plików. Deno nie jest tam już potrzebne.

- stary `dist/` jest najpierw usuwany
- powstaje też `404.html`
- ożywiane komponenty działają, bo ich kod jest zapisany jako JavaScript

Strona projektu na GitHub Pages leży pod podadresem, np. `/moj-projekt/`. Podaj go w zmiennej `BASE`:

```powershell
$env:BASE = "/moj-projekt/"; deno task ghpages
```

```sh
BASE=/moj-projekt/ deno task ghpages
```

Pierwszy zapis jest dla PowerShell, drugi dla Linuksa i Maca.

## Polecenia paczki

Najprościej z menu:

```sh
deno run -A jsr:@cis/tsx-web --ui --lang pl
```

W projekcie to samo daje `deno task x --ui`. `deno task x` uruchamia paczkę w wersji wpisanej w `deno.jsonc` projektu, a przy `links` wersję z dysku.

### Flagi globalne

| Flaga | Co robi |
| --- | --- |
| `--ui` | menu w terminalu: wybór polecenia i jego opcji |
| `--lang <en\|pl>` | język menu i komunikatów; bez niej angielski, a `--ui` najpierw pyta |
| `--dry-run` | tylko wypisuje, co polecenie by zrobiło |
| `-h`, `--help` | pomoc do polecenia, a bez polecenia pełny poradnik |
| `-v`, `--version` | wersja użytej paczki, jej źródło (dysk przy `links` albo JSR) i dla dysku commit |

### Wszystkie polecenia

```sh
deno run -A jsr:@cis/tsx-web init "Moja strona" --repo moja-strona
deno run -A jsr:@cis/tsx-web outdated
deno run -A jsr:@cis/tsx-web libs signals
deno run -A jsr:@cis/tsx-web new page koty/czarne
deno run -A jsr:@cis/tsx-web routes
deno run -A jsr:@cis/tsx-web doctor
deno run -A jsr:@cis/tsx-web fix-types
deno run -A jsr:@cis/tsx-web check-remap
deno run -A jsr:@cis/tsx-web fix-remap
deno run -A jsr:@cis/tsx-web list
deno run -A jsr:@cis/tsx-web stop 8001
deno run -A jsr:@cis/tsx-web stop all
```

Z dysku zamiast `jsr:@cis/tsx-web` podajesz ścieżkę, np. `../tsx-web/mod.ts`.

- `init` tworzy projekt: [Nowy projekt](https://github.com/mod-by-cis/tsx-web/wiki/Nowy-projekt).
- `outdated` (krócej `old`) pokazuje biblioteki, które mają nowszą wersję.
- `libs` wypisuje biblioteki z zestawu tsx-web: co z nich można zaimportować, z opisem i gotową linią importu. Ze słowem, np. `libs signals`, pokazuje tylko pasujące.
- `new` tworzy plik z dobrą końcówką i szkieletem kodu: `new page koty/czarne`, `new hydration web/routes/koty/Licznik`, `new element code/Karta`, `new fragment code/Stopka`, `new layout koty`, `new state koty`. Obok powstaje pusty `.css`, chyba że dopiszesz `--no-css`. Istniejących plików nie nadpisuje. Zobacz [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu).
- `routes` w folderze projektu wypisuje mapę stron: adres, tytuł (w nawiasie domyślny z `ConfigTSXWEB.toml`), `guide`, ramy `_layout.tsx` i pliki `_state.ts`, które obejmują stronę. Wczytuje strony jak serwer, ale portu nie otwiera.
- `doctor` w folderze projektu robi wszystkie sprawdzenia bez uruchamiania serwera: pliki projektu, biblioteki w porównaniu ze spisem, strony (ramy, `guide`, zasięg `_state.ts`), komponenty ożywiane (czy loader zamienia je na JavaScript) osierocone pliki `.css` i `types/` w porównaniu z paczką. Każdy krok dostaje `ok`, `uwaga` albo `błąd`; przy błędzie kod wyjścia to 1.
- `fix-types` odświeża `types/` plikami typów z paczki: brakujący tworzy, inny zastępuje (stara wersja idzie do `trash/types/`), taki sam pomija. Innych plików w `types/` nie dotyka.
- `check-remap` porównuje `deno.jsonc` ze spisem bibliotek tsx-web; niczego nie zmienia.
- `fix-remap` dopisuje i poprawia wiersze ze spisu w `deno.jsonc` oraz nazwy w `browser-imports`: [Skąd importować](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować).
- `list` pokazuje działające serwery 🌐️TSX-WEB: port, rodzaj, numer procesu i folder.
- `stop 8001` zatrzymuje serwer na tym porcie.
- `stop all` zatrzymuje wszystkie serwery 🌐️TSX-WEB.
- samo `stop` niczego nie zatrzymuje, tylko pokazuje listę.

### Nowsze wersje bibliotek

`outdated` czyta `deno.jsonc` i pyta esm.sh oraz JSR o najnowsze wersje:

```
preact  11.2.0  → 11.3.0
katex   0.19.1  = up to date / aktualna
```

- niczego nie zmienia, wersję wpisujesz sam
- inny folder podajesz na końcu: `outdated nazwa-projektu`
- w folderze bez `deno.jsonc` sprawdza wersje, które `init` wpisuje do nowych projektów

Deno ma podobne polecenie, [`deno outdated`](https://docs.deno.com/runtime/reference/cli/outdated/), ale ono nie sprawdza adresów `https://esm.sh`.

### Dlaczego `stop` jest bezpieczne

Każdy serwer zapisuje się w spisie i trzyma blokadę na swoim pliku. Gdy serwer się kończy, nawet nagle, system sam zdejmuje blokadę. `stop` rusza tylko procesy z blokadą. Obcego programu nie zatrzyma, nawet jeśli zajmuje podany port.

Spis leży w folderze użytkownika:

- Windows: `%LOCALAPPDATA%\tsx-web\processes`
- Linux i Mac: `~/.local/state/tsx-web/processes`

## Zmienne środowiskowe

| Zmienna | Do czego |
| --- | --- |
| `RELOAD=1` | włącza tryb testów; ustawia ją `dev` |
| `BASE` | podadres strony w `ghpages` |
| `TSGO` | pełna ścieżka do TypeScriptu 7: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader) |
| `DENO_SERVE_ADDRESS` | adres, od którego `dev` szuka wolnego portu, np. `tcp:0.0.0.0:9000` |

## Czytaj dalej

- [`deno task`](https://docs.deno.com/runtime/reference/cli/task/): jak działają polecenia z `deno.jsonc`
- [Czym jest Deno](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Deno)
