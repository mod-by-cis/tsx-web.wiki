**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Deno-and-Ende-loading-modules)

Najmniej widoczna część, a najtrudniejsza do zastąpienia. Deno i Ende biorą plik `.tsx` i po prostu go uruchamiają. Część spisu [Co bierzemy z Deno i Ende](https://github.com/mod-by-cis/tsx-web/wiki/Co-bierzemy-z-Deno-i-Ende).

## Co robi środowisko, gdy wczytuje stronę

1. Czyta `site/routes/index.tsx`.
2. Zamienia TSX na JavaScript.
3. Szuka importów i dla każdego ustala prawdziwy adres.
4. Pobiera brakujące pliki z JSR i esm.sh, a potem trzyma je na dysku.
5. Powtarza to dla każdego importowanego pliku.
6. Wykonuje gotowy JavaScript.

## Co z tego bierzemy

| Umiejętność | Przykład | Kiedy |
| --- | --- | --- |
| uruchamianie `.ts` i `.tsx` wprost | `start.ts`, strony, silnik | **strona** |
| mapa importów z `deno.json` | `@cis/tsx-web`, `@/`, `preact` | **strona** |
| adresy `jsr:` | silnik i jego zależności | **strona** |
| adresy `https://` | Preact z esm.sh | **strona** |
| import z adresem policzonym w kodzie | `await import( adres )` dla stron znalezionych w `site/routes/` | **strona** |
| plik jako tekst | `import css from "./page.css" with { type: "text" }` | **strona** |
| plik jako JSON | `with { type: "json" }`, numer wersji paczki | init |
| `import.meta.url` | skąd jest ten plik, gdzie jest projekt | **strona** |
| `import.meta.main` | czy paczkę uruchomiono jako polecenie | init, spis |
| pole `links` | paczka z dysku zamiast z JSR | praca nad TSX-WEB |
| `deno task` | polecenia `czytaj`, `czytaj-pisz`, `ghpages` | wygoda |

## Czy ma to WASI

**Nie.** WASI daje pliki, sieć i zegar, ale nie wie, czym jest JavaScript. Te umiejętności trzeba zbudować. Są dwie części:

- **znajdowanie modułów**: odczytać mapę importów, ustalić adres, pobrać, zapamiętać. To zwykły program, można go napisać w Rust.
- **wykonywanie**: do tego potrzebny jest silnik JavaScriptu.

Obie opisuje [Co musi zawierać WASM](https://github.com/mod-by-cis/tsx-web/wiki/Co-musi-zawierać-WASM).

## Skąd środowisko zna reguły

- [Mapy importów w standardzie HTML](https://html.spec.whatwg.org/multipage/webappapis.html#import-maps)
- [Moduły w ECMAScript](https://tc39.es/ecma262/#sec-modules)
- [Import jako tekst: propozycja TC39](https://github.com/tc39/proposal-import-text)
- [API rejestru JSR](https://jsr.io/docs/api): jak pobrać paczkę bez Deno
- [Moduły w Deno](https://docs.deno.com/runtime/fundamentals/modules/)
