**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex)

Tex pokazuje wzory matematyczne. Piszesz je w składni [LaTeX](https://www.latex-project.org/).

```tsx
import { tex, texBlock } from "@cis/tsx-web/pipes/tex";

<p>Pole koła: {tex`\pi r^2`}</p>

{texBlock`
	x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
`}
```

- `tex` to wzór w zdaniu
- `texBlock` to wzór na środku, w osobnej linii

Ukośniki i klamry piszesz normalnie. Tylko `${…}` wstawia wartość z kodu:

```tsx
{tex`n = ${liczba}`}
```

## Jak to działa

Wzór powstaje **na serwerze**. Przeglądarka dostaje gotowy HTML i arkusz stylów, bez JavaScriptu. Dlatego Tex nie działa w [ożywianych komponentach](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration).

Wzory rysuje biblioteka [KaTeX](https://katex.org/), kod: <https://github.com/KaTeX/KaTeX>. Podaje ją [plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy) jako `katex`.

## Błąd we wzorze

Błąd nie zatrzymuje strony. KaTeX pokazuje zły fragment na czerwono.

## Czytaj dalej

- [Lista poleceń KaTeX](https://katex.org/docs/supported)
- [Wikibooks: LaTeX, wzory matematyczne](https://en.wikibooks.org/wiki/LaTeX/Mathematics)
