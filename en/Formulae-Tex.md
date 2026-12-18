[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex) · **English**

Tex shows mathematical formulae. You write them in [LaTeX](https://www.latex-project.org/) syntax.

```tsx
import { tex, texBlock } from "@cis/tsx-web/pipes/tex";

<p>Area of a circle: {tex`\pi r^2`}</p>

{texBlock`
	x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
`}
```

- `tex` is a formula in a sentence
- `texBlock` is a centred formula on its own line

You type backslashes and braces normally. Only `${…}` inserts a value from the code:

```tsx
{tex`n = ${number}`}
```

## How it works

The formula is made **on the server**. The browser gets finished HTML and a stylesheet, with no JavaScript. That is why Tex does not work in [hydrated components](https://github.com/mod-by-cis/tsx-web/wiki/Hydration).

The [KaTeX](https://katex.org/) library draws the formulae; its code: <https://github.com/KaTeX/KaTeX>. The [start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file) supplies it as `katex`.

## An error in a formula

An error does not stop the page. KaTeX shows the wrong part in red.

## Read on

- [The list of KaTeX commands](https://katex.org/docs/supported)
- [Wikibooks: LaTeX, mathematics](https://en.wikibooks.org/wiki/LaTeX/Mathematics)
