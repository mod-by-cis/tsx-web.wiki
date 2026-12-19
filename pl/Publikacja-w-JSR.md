**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Publishing-to-JSR)

Jak wydać nową wersję 🌐️TSX-WEB w [JSR](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JSR). Ta strona jest dla opiekuna paczki.

## Krok po kroku

1. Zmień `version` w `deno.json`, np. na `0.1.2`.
2. Sprawdź paczkę: `deno publish --dry-run`.
3. Zrób commit na gałęzi `main` i wypchnij go.
4. Dodaj tag o tej samej nazwie co wersja i wypchnij go: `git tag -a 0.1.2 -m "TSX-WEB 0.1.2"`, potem `git push origin 0.1.2`.

Resztę robi GitHub Actions (`.github/workflows/publish.yml`). Sprawdza, czy tag leży na `main` i czy zgadza się z `version`, uruchamia `deno fmt --check` i `deno lint`, a potem `deno publish`. Publikacja z GitHub Actions daje paczce dowód pochodzenia (*provenance*) i wpis w publicznym dzienniku przejrzystości. Postęp widać w zakładce **Actions** repozytorium.

Wydanie na GitHub (opis zmian) robisz osobno, np. `gh release create 0.1.2 --notes-file …`.

**Wydanej wersji nie da się zmienić ani podmienić.** Błąd poprawia się następną wersją. Złą wersję można oznaczyć jako wycofaną (*yank*): nowe projekty jej nie wybiorą, a stare dalej działają.

## Co trafia do paczki

Wszystko z folderu oprócz tego, co wyklucza `.gitignore` i pole `publish.exclude` w `deno.json`. Wykrzyknik cofa wykluczenie: `"!types/"` znaczy „`types/` jednak wyślij”. Jest to potrzebne, bo `deno.json` wyklucza `types/` ze sprawdzania, a `init` kopiuje te pliki do projektów.

`deno publish --dry-run` wypisuje pełną listę plików.

## Numer wersji

Trzy liczby według [SemVer](https://semver.org/lang/pl/): `1.4.2`.

| Zmiana | Rośnie |
| --- | --- |
| stary kod użytkownika przestaje działać | pierwsza liczba |
| coś nowego, stare działa | druga |
| poprawka | trzecia |

Dopóki pierwsza liczba to `0`, zasada jest ostrzejsza: zmianą psującą jest już druga liczba. Dlatego `^0.1.0` w projekcie weźmie `0.1.5`, ale `0.2.0` już nie.

Wersje próbne mają dopisek, np. `0.2.0-rc.1`. Zwykły zakres takich wersji nie wybiera: `^0.2.0` nie weźmie `0.2.0-rc.1`. `init` wpisuje do projektu zakres z wersją paczki, którą uruchomiono, np. `^0.1.0`.

## Czego pilnuje JSR

- Paczka nie importuje z `https://`. Dlatego Preact podaje projekt: [Plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy).
- Eksportowane funkcje mają wypisane typy. Bez nich JSR ostrzega o [wolnych typach](https://jsr.io/docs/about-slow-types).
- Opis z komentarzy `/** … */` staje się dokumentacją na stronie paczki.

JSR daje też paczce [ocenę](https://jsr.io/docs/scoring), między innymi za opisy i zgodność ze środowiskami.

## Środowiska

W ustawieniach paczki na JSR zaznaczone są dwa środowiska:

| Środowisko | Zgodność | Dlaczego |
| --- | --- | --- |
| 🦕 Deno | ✅ | serwer i polecenia (`mod.ts`) używają API Deno |
| 🌐 przeglądarki | ✅ | `page/*`, `pipes/tec`, `routes/bindtitle` i `elements/*` nie sięgają do API Deno; silnik wysyła je do przeglądarki w komponentach ożywianych |
| Node.js, Bun, Cloudflare Workers | ❌ | serwer potrzebuje API Deno |

`pipes/tex` i `routes/guidebar` działają tylko na serwerze: [Co można importować](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować). Ende nie ma na liście JSR, więc nie da się go tam zaznaczyć.

## Czytaj dalej

- [Publikowanie paczek: dokumentacja JSR](https://jsr.io/docs/publishing-packages)
- [`deno publish`](https://docs.deno.com/runtime/reference/cli/publish/)
- [Rozwiązywanie problemów](https://jsr.io/docs/troubleshooting)
