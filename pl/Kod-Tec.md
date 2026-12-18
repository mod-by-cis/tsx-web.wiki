**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec)

Tec pokazuje kod na stronie dosłownie, tak jak go wpiszesz. Może go też pokolorować.

```tsx
import { tec, tecs } from "@cis/tsx-web/pipes/tec";
```

## W linii i w bloku

```tsx
<p>Zmienna {tec`const x = 1;`} i to samo z kolorami: {tec( "ts" )`const x = 1;`}</p>

{tecs( "ts" )`
	function dodaj( a: number, b: number ): number {
		return a + b;
	}
`}
```

- `tec` to krótki kod w zdaniu
- `tecs` to blok na wiele linii
- nazwa języka w nawiasie włącza kolory

Znaki `<`, `{` i `\` piszesz normalnie. Wyjątki są dwa: odwrotny apostrof to `` \` ``, a dosłowne `${` to `\${`.

## Języki

`bash`, `css`, `javascript`, `json`, `rust`, `typescript`, `xml` i ich krótsze nazwy, np. `ts`, `tsx`, `js`, `html`, `rs`, `sh`.

## Bloki obok siebie

```tsx
{tecs( { lang: "json", widthTrim: "50%" } )`{ "a": 1 }`}
{tecs( { lang: "json", widthTrim: "50%" } )`{ "a": 2 }`}
```

Odstęp jest wliczony w szerokość, więc dwa razy `50%` mieści się w jednym rzędzie.

## Tekst ze zmiennej

Gdy kod masz w zmiennej, użyj komponentu:

```tsx
<Tec block lang="rust">{tekst}</Tec>
```

## Skąd kolory

Koloruje biblioteka [highlight.js](https://highlightjs.org/), kod: <https://github.com/highlightjs/highlight.js>. Podaje ją [plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy) jako `hljs`. Bez kolorów Tec działa także bez niej.

Na zwykłej stronie kolory powstają na serwerze i przeglądarka nie pobiera highlight.js. W ożywianym komponencie `highlight.js` jest dołączany sam.
