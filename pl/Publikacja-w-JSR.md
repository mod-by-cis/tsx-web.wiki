**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Publishing-to-JSR)

Jak wydać nową wersję TSX-WEB w [JSR](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JSR). Ta strona jest dla opiekuna paczki.

## Krok po kroku

1. Za pierwszym razem utwórz paczkę `tsx-web` w zakresie `@cis` na <https://jsr.io/new>.
2. Zmień `version` w `deno.json`.
3. Sprawdź paczkę: `deno publish --dry-run`.
4. Zrób commit. `deno publish` nie wyśle plików, które nie są zapisane w Git.
5. Wyślij: `deno publish`. Otworzy się przeglądarka z prośbą o potwierdzenie.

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

## W następnej wersji

Wersja `0.1.0` ma ocenę 94%. Brakujące dwa punkty dodamy w kolejnej wersji:

- 🔏 **pochodzenie (provenance):** paczka będzie publikowana z GitHub Actions, a nie z komputera autora; każda wersja dostanie wpis w publicznym dzienniku przejrzystości
- 🧭 **drugie środowisko:** JSR liczy tylko Deno, Node.js, Bun, Cloudflare Workers i przeglądarki, a Ende na tej liście nie ma; które środowisko dojdzie, ustalimy przed tą wersją

## Czytaj dalej

- [Publikowanie paczek: dokumentacja JSR](https://jsr.io/docs/publishing-packages)
- [`deno publish`](https://docs.deno.com/runtime/reference/cli/publish/)
- [Rozwiązywanie problemów](https://jsr.io/docs/troubleshooting)
