[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować) · **English**

You import ready-made parts from the `@cis/tsx-web` package. Each has its own address, so a page gets only what it uses.

| Address | What it gives | Page |
| --- | --- | --- |
| `@cis/tsx-web` | `start` | [Start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file) |
| `@cis/tsx-web/guidebar` | `RoutesGuide` | [Navigation (RoutesGuide)](https://github.com/mod-by-cis/tsx-web/wiki/Navigation-RoutesGuide) |
| `@cis/tsx-web/island` | `island` | [Islands](https://github.com/mod-by-cis/tsx-web/wiki/Islands) |
| `@cis/tsx-web/title` | `Title`, `TitleSection`, `TitleArticle` | [Headings (Title)](https://github.com/mod-by-cis/tsx-web/wiki/Headings-Title) |
| `@cis/tsx-web/table` | `Table`, `Box`, `Row`, `Col`, `powtorz` | [Table](https://github.com/mod-by-cis/tsx-web/wiki/Table-widget) |
| `@cis/tsx-web/tec` | `tec`, `tecs`, `Tec` | [Code (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec) |
| `@cis/tsx-web/tex` | `tex`, `texBlok`, `Tex` | [Formulae (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex) |

## `@cis/tsx-web` or `jsr:@cis/tsx-web`

It is the same package.

- `jsr:@cis/tsx-web` is the **full address**. It works everywhere, also in the terminal.
- `@cis/tsx-web` is a **short name**. It works in a project because `deno.json` says what it means:

```json
"imports": {
	"@cis/tsx-web": "jsr:@cis/tsx-web@^0.1.0"
}
```

Use the short name in the files of the site. You then change the version in one place. More: [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from).

## What islands may use

Island code runs in the browser, so not every import makes sense there.

| Address | Page | Island |
| --- | --- | --- |
| `/island` | yes | yes |
| `/title`, `/table`, `/tec` | yes | yes |
| `/tex` | yes | no: formulae are made on the server |
| `/guidebar` | yes | no: navigation is made on the server |

## Styles

The parts have their own CSS. It goes only to pages that use them. You do not have to include it anywhere.

## An example page

```tsx
import { RoutesGuide } from "@cis/tsx-web/guidebar";
import { tec } from "@cis/tsx-web/tec";
import { Title } from "@cis/tsx-web/title";

export const tytul = "About cats";
export const guide = RoutesGuide( { pos: "B", name: "Cats" } );

export default function AboutCats() {
	return (
		<main class="page">
			<Title level="h1">About cats</Title>
			<p>A cat in code: {tec`const cat = "Tibbles";`}</p>
		</main>
	);
}
```

`tytul` is the page title; the name is Polish.
