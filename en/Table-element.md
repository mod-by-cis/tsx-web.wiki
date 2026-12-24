[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Tabela-Table) · **English**

`Table` is a grid on which you arrange parts of a page. First you say how many columns and rows it has, then you place fields on it.

```tsx
import { Box, Col, repeat, Row, Table } from "@u/table";

<Table cols={[ "1fr", "2fr" ]} rows={[ "auto", "auto" ]} gapX="1rem" gapY="1rem">
	<Row row={1}>The whole first row</Row>
	<Box start={[ 1, 2 ]}>Left side</Box>
	<Box start={[ 2, 2 ]}>Right side, twice as wide</Box>
</Table>
```

## Fields

| Element | What it takes up | Position |
| --- | --- | --- |
| `Box` | any rectangle | `start={[ column, row ]}`, optionally `end` |
| `Row` | a whole row | `row={1}` or `row={[ 2, 3 ]}` |
| `Col` | a whole column | `col={1}` or `col={[ 1, 2 ]}` |

Numbers start from 1. A `Box` without `start` goes to the next free place. `Box`, `Row` and `Col` must be directly inside `Table`.

## Sizes

| Value | Meaning | Where |
| --- | --- | --- |
| `"auto"` | by content | columns and rows |
| `"min"` | as little as possible | columns and rows |
| `"12rem"`, `"40%"` | fixed size | columns and rows |
| `{ min: "10rem", max: "20rem" }` | by content, within limits | columns and rows |
| `"max"` | all the remaining space, shared equally | columns only |
| `"2fr"` | like `"max"`, but weighted | columns only |
| `"fill1"` | screen height between the bars | rows only |

With gaps, use `fr` rather than per cent: 40% + 60% + a gap does not fit in the table.

`repeat` ("repeat") gives many identical columns:

```tsx
<Table cols={repeat( 12, "max" )} rows={[ "auto" ]}>…</Table>
```

## The whole table

- `width`: `"100%"` by default. A larger value scrolls horizontally.
- `height`: without it the table is as high as its content. With it you can scroll vertically.
- `gapX`, `gapY`: gaps between columns and rows.

## The header of a field

```tsx
<Row row={3} headerShow="W" headerLabel="DENO" headerDisplay={[ "center", -90 ]}>…</Row>
```

- `headerShow`: on which side. `N` top, `S` bottom, `E` right, `W` left.
- `headerLabel`: the header text.
- `headerDisplay`: position (`start`, `center`, `end`) and rotation (`0`, `90`, `-90`).

## A bar that stays put

An element with `data-sticky-bar="top"` or `data-sticky-bar="bottom"` is measured as a bar at the top or bottom of the screen. A `"fill1"` row takes exactly the space between them. [`HrefList`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#hreflist-footer-with-links), for example, is such a bar at the bottom.

## When to use a plain `<table>`

For data in rows, e.g. a price list, the plain [`<table>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table) element is better. A screen reader can then tell which number belongs to which column. `Table` is for arranging parts of a page.

## Read on

- [CSS grid on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout)
- [What is CSS](https://github.com/mod-by-cis/tsx-web/wiki/What-is-CSS)
