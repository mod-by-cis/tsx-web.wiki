[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować) · **English**

You import ready-made parts from the `@cis/tsx-web` package. Each has its own address, so a page gets only what it uses.

| Address | What it gives | Page |
| --- | --- | --- |
| `@cis/tsx-web` | `start` | [Start file](https://github.com/mod-by-cis/tsx-web/wiki/Start-file) |
| `@cis/tsx-web/routes/guidebar` | `RoutesGuide` | [Navigation (RoutesGuide)](https://github.com/mod-by-cis/tsx-web/wiki/Navigation-RoutesGuide) |
| `@cis/tsx-web/page/hydration` | `hydrate` | [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration) |
| `@cis/tsx-web/page/error-boundary` | `ErrorBoundary` | [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration#guard-errorboundary) |
| `@cis/tsx-web/routes/bindtitle` | `Title` | [Headings (Title)](https://github.com/mod-by-cis/tsx-web/wiki/Headings-Title) |
| `@cis/tsx-web/elements/title` | `TitleSection`, `TitleArticle` | [Headings (Title)](https://github.com/mod-by-cis/tsx-web/wiki/Headings-Title) |
| `@cis/tsx-web/elements/table` | `Table`, `Box`, `Row`, `Col`, `repeat` | [Table](https://github.com/mod-by-cis/tsx-web/wiki/Table-element) |
| `@cis/tsx-web/pipes/tec` | `tec`, `tecs`, `Tec` | [Code (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Code-Tec) |
| `@cis/tsx-web/pipes/tex` | `tex`, `texBlock`, `Tex` | [Formulae (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Formulae-Tex) |

The beginning of the address says what a part is:

- `routes`: addresses and navigation
- `page`: hydration, the parts of a page that react to the user
- `pipes`: pipes, that is tagged templates (`` tec`…` ``, `` tec( "ts" )`…` ``) for code and formulae; they are in every project. See [What a pipe is](https://github.com/mod-by-cis/tsx-web/wiki/Project-files#what-a-pipe-is)
- `elements`: new HTML tags, optional

## `@cis/tsx-web` or `jsr:@cis/tsx-web`

It is the same package.

- `jsr:@cis/tsx-web` is the **full address**. It works everywhere, also in the terminal.
- `@cis/tsx-web` is a **short name**. It works in a project because `deno.json` says what it means:

```json
"imports": {
	"@cis/tsx-web": "jsr:@cis/tsx-web@^0.1.0-rc.1"
}
```

Use the short name in the files of the site. You then change the version in one place. More: [Where to import from](https://github.com/mod-by-cis/tsx-web/wiki/Where-to-import-from).

## What hydrated components may use

The code of a hydrated component runs in the browser, so not every import makes sense there.

| Address | Page | Hydrated component |
| --- | --- | --- |
| `/page/hydration`, `/page/error-boundary` | yes | yes |
| `/routes/bindtitle`, `/elements/title`, `/elements/table`, `/pipes/tec` | yes | yes |
| `/pipes/tex` | yes | no: formulae are made on the server |
| `/routes/guidebar` | yes | no: navigation is made on the server |

## Styles

The parts have their own CSS. It goes only to pages that use them. You do not have to include it anywhere.

## An example page

```tsx
import { RoutesGuide } from "@cis/tsx-web/routes/guidebar";
import { tec } from "@cis/tsx-web/pipes/tec";
import { Title } from "@cis/tsx-web/routes/bindtitle";

export const title = "About cats";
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

`title` is the page title; the name is Polish.
