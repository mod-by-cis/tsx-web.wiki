**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Commands)

Są dwa rodzaje poleceń. Pierwsze uruchamiasz **w projekcie** przez `deno task`. Drugie należą do **samej paczki** i działają z każdego folderu.

## W projekcie

| Polecenie | Kiedy | Co robi |
| --- | --- | --- |
| `deno task czytaj-pisz` | piszesz stronę | serwer testowy, przeładowuje stronę po zapisaniu pliku |
| `deno task czytaj` | pokazujesz stronę | serwer pod stałym adresem |
| `deno task ghpages` | publikujesz pliki | zapisuje gotową stronę w `dist/` |

### `czytaj-pisz`: do pracy

Serwer pilnuje całego projektu poza `dist/`, `__to_delete/` i `.git/`. Po zmianie uruchamia się od nowa, a otwarta strona sama się przeładowuje.

Gdy port 8000 jest zajęty, bierze następny wolny i mówi o tym. Po zapisaniu pliku zostaje pod tym samym adresem.

### `czytaj`: stały adres

Port jest ustalony z góry, domyślnie 8000. Gdy jest zajęty, serwer się **nie** uruchomi i pokaże błąd. Tak ma być: strona pod stałym adresem nie może po cichu przenieść się gdzie indziej.

Inny port wpisujesz w `deno.json`:

```json
"czytaj": "deno serve -A --port=80 start.ts"
```

Więcej opcji: [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/).

### `ghpages`: zwykłe pliki

Zapisuje całą stronę w folderze `dist/` jako HTML, CSS i JavaScript. Taki folder można położyć na [GitHub Pages](https://docs.github.com/en/pages) albo na dowolnym serwerze plików. Deno nie jest tam już potrzebne.

- stary `dist/` jest najpierw usuwany
- powstaje też `404.html`
- ożywiane komponenty działają, bo ich kod jest zapisany jako JavaScript

Strona projektu na GitHub Pages leży pod podadresem, np. `/moj-projekt/`. Podaj go w zmiennej `BAZA`:

```powershell
$env:BAZA = "/moj-projekt/"; deno task ghpages
```

```sh
BAZA=/moj-projekt/ deno task ghpages
```

Pierwszy zapis jest dla PowerShell, drugi dla Linuksa i Maca.

## Polecenia paczki

```sh
deno run -A jsr:@cis/tsx-web init nazwa-projektu
deno run -A jsr:@cis/tsx-web outdated
deno run -A jsr:@cis/tsx-web list
deno run -A jsr:@cis/tsx-web stop 8001
deno run -A jsr:@cis/tsx-web stop all
```

Z dysku zamiast `jsr:@cis/tsx-web` podajesz ścieżkę, np. `../tsx-web/mod.ts`.

- `init` tworzy projekt: [Nowy projekt](https://github.com/mod-by-cis/tsx-web/wiki/Nowy-projekt).
- `outdated` pokazuje biblioteki, które mają nowszą wersję.
- `list` pokazuje działające serwery TSX-WEB: port, rodzaj, numer procesu i folder.
- `stop 8001` zatrzymuje serwer na tym porcie.
- `stop all` zatrzymuje wszystkie serwery TSX-WEB.
- samo `stop` niczego nie zatrzymuje, tylko pokazuje listę.

### Nowsze wersje bibliotek

`outdated` czyta `deno.json` i pyta esm.sh oraz JSR o najnowsze wersje:

```
preact  11.2.0  → 11.3.0
katex   0.19.1  = up to date / aktualna
```

- niczego nie zmienia, wersję wpisujesz sam
- inny folder podajesz na końcu: `outdated nazwa-projektu`
- w folderze bez `deno.json` sprawdza wersje, które `init` wpisuje do nowych projektów

Deno ma podobne polecenie, [`deno outdated`](https://docs.deno.com/runtime/reference/cli/outdated/), ale ono nie sprawdza adresów `https://esm.sh`.

### Dlaczego `stop` jest bezpieczne

Każdy serwer zapisuje się w spisie i trzyma blokadę na swoim pliku. Gdy serwer się kończy, nawet nagle, system sam zdejmuje blokadę. `stop` rusza tylko procesy z blokadą. Obcego programu nie zatrzyma, nawet jeśli zajmuje podany port.

Spis leży w folderze użytkownika:

- Windows: `%LOCALAPPDATA%\tsx-web\processes`
- Linux i Mac: `~/.local/state/tsx-web/processes`

## Zmienne środowiskowe

| Zmienna | Do czego |
| --- | --- |
| `PRZELADUJ=1` | włącza tryb testów; ustawia ją `czytaj-pisz` |
| `BAZA` | podadres strony w `ghpages` |
| `TSGO` | pełna ścieżka do TypeScriptu 7: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader) |
| `DENO_SERVE_ADDRESS` | adres, od którego `czytaj-pisz` szuka wolnego portu, np. `tcp:0.0.0.0:9000` |

## Czytaj dalej

- [`deno task`](https://docs.deno.com/runtime/reference/cli/task/): jak działają polecenia z `deno.json`
- [Czym jest Deno](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Deno)
