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

Długie adresy wpisujesz raz, w `deno.jsonc`, i nadajesz im krótkie nazwy:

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

## Skróty części paczki

`init` dopisuje też cztery skróty z ukośnikiem: `@u/`, `@h/`, `@p/` i `@c/`. Dzięki nim piszesz `@u/section` zamiast `@cis/tsx-web/elements/universal/section`. Lista: [Co można importować](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować#części-ze-skrótem).

## Dlaczego podawać wersję

`https://esm.sh/preact` znaczy „najnowsza”. Jutro może to być inna wersja i strona zachowa się inaczej. Zapis `@11.3.0` zawsze daje to samo.

Dodatkowo Deno zapisuje w `deno.lock` sumy kontrolne pobranych plików. Gdy plik pod tym samym adresem się zmieni, Deno to zgłosi.

## Biblioteki w przeglądarce

Ożywiany komponent może użyć tylko bibliotek z listy `browser-imports` w [Ustawieniach](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#browser-imports). Muszą mieć adres `https://`, bo przeglądarka nie zna `jsr:`. Wyjątkiem są części samej paczki, np. `@u/…`, `@h/…`, `@p/tec` i `@c/…`: ich pliki silnik podaje przeglądarce sam.

## Zestaw tsx-web: `@cis/tsx-web/remap/…`

Biblioteki, których tsx-web używa albo które oferuje, są spisane w paczce, w folderze `mapping/`: każda z wersją, adresem i listą tego, co z niej można zaimportować. `init` wpisuje je do `deno.jsonc` dwa razy: pod zwykłą nazwą i pod nazwą z przedrostkiem `@cis/tsx-web/remap/`.

```tsx
import { useState } from "@cis/tsx-web/remap/preact/hooks";
import { signal } from "@cis/tsx-web/remap/@preact/signals";
```

Taki import od razu mówi, że biblioteka pochodzi z zestawu tsx-web. Obie nazwy prowadzą do tego samego adresu, więc dają ten sam moduł. Zwykłe nazwy muszą zostać, bo biblioteki z esm.sh mają w swoim kodzie gołe `"preact"`.

Wersje ustala tsx-web. Przy starcie silnik porównuje `deno.jsonc` z tym spisem: inny adres zatrzymuje start, brak wiersza daje ostrzeżenie. W obu przypadkach silnik wypisuje wiersze do wpisania. Sam je dopisze polecenie `deno run -A jsr:@cis/tsx-web fix-remap`.

## Inne miejsca

- [jsDelivr](https://www.jsdelivr.com/) i [unpkg](https://unpkg.com/): pliki z npm bez przerabiania. Nie każda paczka zadziała tak wprost.
- [deno.land/x](https://deno.land/x): starszy zbiór modułów Deno. Nowe paczki trafiają do JSR.

## Czytaj dalej

- [Mapa importów, MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap)
- [Moduły i zależności w Deno](https://docs.deno.com/runtime/fundamentals/modules/)
