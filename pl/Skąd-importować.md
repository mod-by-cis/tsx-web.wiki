**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from)

Gotowe części bierzesz z internetu przez `import`. Nie ma instalowania ani folderu `node_modules`: Deno pobiera plik raz i trzyma go w pamięci podręcznej.

## Rodzaje adresów

| Adres | Skąd | Serwer | Przeglądarka |
| --- | --- | --- | --- |
| `./karta.tsx`, `@/web/…` | z Twojego projektu | tak | tak |
| `jsr:@std/toml` | z [JSR](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JSR) | tak | nie |
| `https://esm.sh/preact` | z [esm.sh](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-esm-sh) | tak | tak |
| `https://raw.githubusercontent.com/…` | z [GitHuba](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-githubusercontent) | tak | nie |
| `npm:…` | z npm | nie używamy | nie |

`npm:` działa w Deno, ale nie ma go w [Ende](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Ende). Te same paczki daje esm.sh.

## Mapa importów

Długie adresy wpisujesz raz, w `deno.json`, i nadajesz im krótkie nazwy:

```json
"imports": {
	"@/": "./",
	"preact": "https://esm.sh/preact@11.3.0",
	"preact/": "https://esm.sh/preact@11.3.0/"
}
```

W kodzie piszesz już tylko nazwę:

```ts
import { h } from "preact";
import { useState } from "preact/hooks";
import Karta from "@/web/elements/Karta.element.tsx";
```

- nazwa **bez ukośnika** to jedna, dokładna rzecz
- nazwa **z ukośnikiem** na końcu obejmuje wszystko, co jest dalej: `preact/hooks`, `preact/jsx-runtime`

Nową wersję wpisujesz w jednym miejscu.

## Dlaczego podawać wersję

`https://esm.sh/preact` znaczy „najnowsza”. Jutro może to być inna wersja i strona zachowa się inaczej. Zapis `@11.3.0` zawsze daje to samo.

Dodatkowo Deno zapisuje w `deno.lock` sumy kontrolne pobranych plików. Gdy plik pod tym samym adresem się zmieni, Deno to zgłosi.

## Biblioteki w przeglądarce

Ożywiany komponent może użyć tylko bibliotek z listy `browser-imports` w [Ustawieniach](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#browser-imports). Muszą mieć adres `https://`, bo przeglądarka nie zna `jsr:`.

## Inne miejsca

- [jsDelivr](https://www.jsdelivr.com/) i [unpkg](https://unpkg.com/): pliki z npm bez przerabiania. Nie każda paczka zadziała tak wprost.
- [deno.land/x](https://deno.land/x): starszy zbiór modułów Deno. Nowe paczki trafiają do JSR.

## Czytaj dalej

- [Mapa importów, MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap)
- [Moduły i zależności w Deno](https://docs.deno.com/runtime/fundamentals/modules/)
