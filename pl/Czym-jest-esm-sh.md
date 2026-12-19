**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-esm-sh)

esm.sh to serwer, który podaje paczki z npm jako **gotowe moduły ES**. Importujesz je zwykłym adresem. Nie potrzebujesz Node, npm ani budowania.

```ts
import { h } from "https://esm.sh/preact@11.3.0";
```

Działa tak samo na serwerze i w przeglądarce. Dlatego 🌐️TSX-WEB bierze stąd Preact, highlight.js i KaTeX.

## Budowa adresu

```
https://esm.sh/preact@11.3.0/hooks
               ──┬─── ──┬─── ──┬──
               paczka wersja  część paczki
```

Poza npm są też inne źródła:

| Źródło | Przykład |
| --- | --- |
| JSR | `https://esm.sh/jsr/@std/encoding@1.0.0/base64` |
| GitHub | `https://esm.sh/gh/microsoft/tslib@v2.8.0` |

Przez `/jsr/` możesz więc użyć paczki z JSR także w **przeglądarce**, gdzie zwykły adres `jsr:` nie działa.

## Dopiski po znaku zapytania

| Dopisek | Co robi |
| --- | --- |
| `?external=preact` | nie dołączaj Preacta, weź go z mapy importów strony |
| `?deps=preact@11.3.0` | użyj dokładnie tej wersji zależności |
| `?alias=react:preact/compat` | zamiast Reacta podaj Preact |
| `?dev` | wersja z opisami błędów, do szukania usterek |
| `?target=es2022` | dla jakich przeglądarek przygotować kod |

Więcej: [opis w repozytorium](https://github.com/esm-dev/esm.sh#readme).

## Najczęstsza pułapka: dwa Preacty

Biblioteka, która sama używa Preacta, może przywieźć **drugi egzemplarz**. Wtedy hooki i sygnały nie działają, a błąd jest niejasny. Ratuje `?external=preact`:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact,@preact/signals-core"
```

## Biblioteki napisane dla Reacta

Wiele z nich zadziała z Preactem przez warstwę zgodności `preact/compat`:

```json
"jakas-biblioteka": "https://esm.sh/jakas-biblioteka@1.0.0?alias=react:preact/compat,react-dom:preact/compat&external=preact"
```

Nie każda. Trzeba to sprawdzić. Szerzej: [preact/compat](https://preactjs.com/guide/v11/differences-to-react).

## Gdy nie ma internetu

Deno pamięta pobrane pliki, więc serwer wystartuje bez sieci. Przeglądarka pobiera Preact z esm.sh, więc za pierwszym razem potrzebuje połączenia.

## Czytaj dalej

- [Strona esm.sh](https://esm.sh/)
- [Kod](https://github.com/esm-dev/esm.sh)
- [Preact bez budowania](https://preactjs.com/guide/v11/no-build-workflows)
