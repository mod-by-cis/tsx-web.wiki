**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Start-file)

`start.ts` to jedyny plik, który łączy Twój projekt z TSX-WEB. Tworzy go `init`.

```ts
import { start } from "@cis/tsx-web";
import * as preact from "preact";
import { renderToString } from "preact-render-to-string";

export default await start( import.meta.url, { preact, renderToString } );
```

## Co tu się dzieje

1. `import.meta.url` to adres tego pliku. Stąd TSX-WEB wie, gdzie jest projekt.
2. `start` czyta ustawienia, szuka stron w `site/routes/` i przygotowuje kod wysp.
3. Zwraca serwer. `export default` oddaje go programowi `deno serve`, który go uruchamia.

## Dlaczego projekt sam podaje Preact

Paczka z JSR nie może pobierać niczego z adresów `https://`, a Preact bierzemy właśnie z [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-esm-sh). Dlatego pobiera go projekt i podaje w `start`.

Jest z tego pożytek: strona i framework mają **ten sam egzemplarz** Preacta. Z dwoma egzemplarzami hooki i konteksty by nie działały. Wersję Preacta wybierasz sam w `deno.json`.

## Dodatki

Kolorowanie kodu i wzory też podajesz tutaj:

```ts
import { start } from "@cis/tsx-web";
import hljs from "highlight.js/lib/common";
import katex from "katex";
import * as preact from "preact";
import { renderToString } from "preact-render-to-string";

export default await start( import.meta.url, { preact, renderToString, hljs, katex } );
```

- `hljs` jest potrzebne dla [Tec](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) z kolorami
- `katex` jest potrzebny dla [Tex](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex)

Gdy czegoś brakuje, błąd mówi dokładnie, co dopisać.

## Typy

`@cis/tsx-web` eksportuje także typy: `Podane` (co przyjmuje `start`), `Serwer` (co zwraca), `PodanyPreact`, `PodanyHljs` i `PodanyKatex`. Na co dzień nie są potrzebne.

## Czytaj dalej

- [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia)
- [`import.meta` w MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import.meta)
- [`deno serve`](https://docs.deno.com/runtime/reference/cli/serve/)
