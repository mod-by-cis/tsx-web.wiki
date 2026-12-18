[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) · **English**

Tec shows code on the page literally, just as you type it. It can also colour it.

```tsx
import { tec, tecs } from "@cis/tsx-web/pipes/tec";
```

## Inline and in a block

```tsx
<p>A variable {tec`const x = 1;`} and the same in colour: {tec( "ts" )`const x = 1;`}</p>

{tecs( "ts" )`
	function add( a: number, b: number ): number {
		return a + b;
	}
`}
```

- `tec` is short code in a sentence
- `tecs` is a block of many lines
- the language name in brackets turns on colours

You type the signs `<`, `{` and `\` normally. There are two exceptions: a backtick is `` \` ``, and a literal `${` is `\${`.

## Languages

`bash`, `css`, `javascript`, `json`, `rust`, `typescript`, `xml` and their shorter names, e.g. `ts`, `tsx`, `js`, `html`, `rs`, `sh`.

## Blocks side by side

```tsx
{tecs( { lang: "json", widthTrim: "50%" } )`{ "a": 1 }`}
{tecs( { lang: "json", widthTrim: "50%" } )`{ "a": 2 }`}
```

The gap is included in the width, so twice `50%` fits in one row.

## Text from a variable

When the code is in a variable, use the component:

```tsx
<Tec block lang="rust">{text}</Tec>
```

## Where the colours come from

The [highlight.js](https://highlightjs.org/) library does the colouring; its code: <https://github.com/highlightjs/highlight.js>. The [start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file) supplies it as `hljs`. Without colours, Tec works without it.

On an ordinary page the colours are made on the server and the browser does not fetch highlight.js. In a hydrated component `highlight.js` is included automatically.
