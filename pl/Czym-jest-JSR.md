**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JSR)

JSR to rejestr paczek dla TypeScriptu i JavaScriptu. Stąd pochodzi 🌐️TSX-WEB.

```ts
import { parse } from "jsr:@std/toml@^1.0.11";
```

## Jak czytać ten adres

| Część | Znaczenie |
| --- | --- |
| `jsr:` | weź z JSR |
| `@std` | **zakres**: czyja to paczka |
| `toml` | nazwa paczki |
| `^1.0.11` | wersja: od 1.0.11, ale przed 2.0.0 |

Przed wersją 1 daszek jest ostrzejszy: `^0.1.0` znaczy od 0.1.0, ale przed 0.2.0.

## Czym różni się od npm

- Autor wysyła **TypeScript**, a nie przerobiony JavaScript. Widzisz prawdziwy kod.
- Są tylko [moduły ES](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JavaScript#moduły).
- Dokumentacja paczki powstaje sama, z komentarzy w kodzie.
- Wydanej wersji nie można podmienić.
- Deno i Ende pobierają paczki same, bez instalowania.

## Czego nie wolno w paczce

Paczka w JSR **nie może importować z adresów `https://`**. Dlatego 🌐️TSX-WEB nie ma w sobie Preacta z esm.sh, a podaje go Twój projekt: [Plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy).

## Co 🌐️TSX-WEB bierze z JSR

| Paczka | Do czego |
| --- | --- |
| [`@hono/hono`](https://jsr.io/@hono/hono) | kierowanie zapytań: [Czym jest Hono](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Hono) |
| [`@std/toml`](https://jsr.io/@std/toml) | czytanie `ConfigTSXWEB.toml` |
| [`@std/jsonc`](https://jsr.io/@std/jsonc) | czytanie `deno.json` z komentarzami |
| [`@deno/loader`](https://jsr.io/@deno/loader) i [`@std/encoding`](https://jsr.io/@std/encoding) | tylko dla loadera `"@deno/loader with node:fs"` |

## Czytaj dalej

- [Strona JSR](https://jsr.io/) i [dokumentacja](https://jsr.io/docs)
- [Dlaczego powstał](https://jsr.io/docs/why)
- [Biblioteka standardowa `@std`](https://jsr.io/@std): sprawdzone, drobne narzędzia
- [Publikacja w JSR](https://github.com/mod-by-cis/tsx-web/wiki/Publikacja-w-JSR)
