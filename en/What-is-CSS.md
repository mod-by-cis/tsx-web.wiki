[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-CSS) · **English**

CSS describes **how a page looks**: colours, fonts, spacing, layout.

```css
.card {
	padding: 1rem;
	border: 1px solid silver;

	& h2 {
		color: darkgreen;
	}
}
```

- `.card` is a **selector**: which elements this concerns
- `padding: 1rem` is a **declaration**: what is to change
- `& h2` is nesting: headings inside the card

## In 🌐️TSX-WEB

You put the `.css` file next to the `.tsx` file, with the same name. 🌐️TSX-WEB includes it by itself, and only where it is needed:

| File | Where it works |
| --- | --- |
| `web/routes/cats/index.css` | only the page `/cats` |
| `Card.element.css` next to `Card.element.tsx` | pages that use that element |
| `web/routes/cats/_layout.css` | the page `/cats` and the pages below it |
| `web/assets/styles.css` | all pages |

### Layers, or who wins

When two rules say different things, you usually have to count which is "stronger". 🌐️TSX-WEB uses **layers** (`@layer`), so the order is simple:

```
engine  <  elements  <  fragments  <  frames  <  page  <  styles.css
```

A later one wins over an earlier one. Your `styles.css` wins over everything. Details: [Project files](https://github.com/mod-by-cis/tsx-web/wiki/Project-files).

For arranging parts of a page there is a ready [Table](https://github.com/mod-by-cis/tsx-web/wiki/Table-element), based on CSS grid.

## The standard

There is no "CSS 4". After CSS 2 the language was split into separate parts called modules: colours, grid, layers. Each develops at its own pace.

From time to time the W3C announces which parts are ready to use. The latest summary is [CSS Snapshot 2026](https://www.w3.org/TR/css-2026/) from June 2026. It is written mainly for browser makers, but it shows the whole well.

## Can browsers do it yet

- [Can I use](https://caniuse.com/): you type a name and see browser versions
- [Baseline](https://web.dev/baseline): a mark that something works in all the main browsers

## Read on

- [CSS at the W3C](https://www.w3.org/Style/CSS/): news and introductions
- [A list of CSS properties, MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [Layers `@layer`, MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@layer)
- [CSS grid, MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout)
- [Flexbox, MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout)
