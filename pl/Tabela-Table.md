**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Table-element)

`Table` to siatka, na której układasz części strony. Najpierw mówisz, ile ma kolumn i wierszy, potem kładziesz na niej pola.

```tsx
import { Box, Col, repeat, Row, Table } from "@u/table";

<Table cols={[ "1fr", "2fr" ]} rows={[ "auto", "auto" ]} gapX="1rem" gapY="1rem">
	<Row row={1}>Cały pierwszy wiersz</Row>
	<Box start={[ 1, 2 ]}>Lewa strona</Box>
	<Box start={[ 2, 2 ]}>Prawa strona, dwa razy szersza</Box>
</Table>
```

## Pola

| Element | Co zajmuje | Położenie |
| --- | --- | --- |
| `Box` | dowolny prostokąt | `start={[ kolumna, wiersz ]}`, opcjonalnie `end` |
| `Row` | cały wiersz | `row={1}` albo `row={[ 2, 3 ]}` |
| `Col` | cała kolumna | `col={1}` albo `col={[ 1, 2 ]}` |

Numery zaczynają się od 1. `Box` bez `start` trafia na następne wolne miejsce. `Box`, `Row` i `Col` muszą być bezpośrednio w `Table`.

## Rozmiary

| Zapis | Znaczenie | Gdzie |
| --- | --- | --- |
| `"auto"` | według treści | kolumny i wiersze |
| `"min"` | tak mało, jak się da | kolumny i wiersze |
| `"12rem"`, `"40%"` | stały rozmiar | kolumny i wiersze |
| `{ min: "10rem", max: "20rem" }` | według treści, w granicach | kolumny i wiersze |
| `"max"` | cała reszta miejsca, po równo | tylko kolumny |
| `"2fr"` | jak `"max"`, ale z wagą | tylko kolumny |
| `"fill1"` | wysokość ekranu między paskami | tylko wiersze |

Przy odstępach używaj `fr`, a nie procentów: 40% + 60% + odstęp nie zmieści się w tabeli.

Wiele takich samych kolumn daje `repeat`:

```tsx
<Table cols={repeat( 12, "max" )} rows={[ "auto" ]}>…</Table>
```

## Cała tabela

- `width`: domyślnie `"100%"`. Większa wartość daje przewijanie w poziomie.
- `height`: bez niej tabela ma wysokość treści. Z nią można przewijać w pionie.
- `gapX`, `gapY`: odstępy między kolumnami i wierszami.

## Nagłówek pola

```tsx
<Row row={3} headerShow="W" headerLabel="DENO" headerDisplay={[ "center", -90 ]}>…</Row>
```

- `headerShow`: po której stronie. `N` góra, `S` dół, `E` prawo, `W` lewo.
- `headerLabel`: tekst nagłówka.
- `headerDisplay`: położenie (`start`, `center`, `end`) i obrót (`0`, `90`, `-90`).

## Pasek, który nie ucieka

Element z `data-sticky-bar="top"` albo `data-sticky-bar="bottom"` jest mierzony jako pasek u góry lub u dołu ekranu. Wiersz `"fill1"` zajmuje dokładnie miejsce między nimi. Taki pasek u dołu daje np. [`HrefList`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#hreflist-stopka-z-linkami).

## Kiedy zwykłe `<table>`

Do danych w rzędach, np. cennika, lepszy jest zwykły znacznik [`<table>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table). Czytnik ekranu odczyta wtedy, która liczba należy do której kolumny. `Table` służy do układania części strony.

## Czytaj dalej

- [Siatka CSS w MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout)
- [Czym jest CSS](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-CSS)
