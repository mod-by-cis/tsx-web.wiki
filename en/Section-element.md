[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Sekcja-Section) · **English**

`Section` is a heading with optional content and a footer under it. It replaces the former `Title`, `TitleSection` and `TitleArticle`.

```tsx
import { Section } from "@u/section";
```

## The heading alone

Without `children`, `Section` gives only the heading group, with no container and no footer:

```tsx
<Section levelNesting={1} title="About cats" />
<Section titleTag="1.1" title="What cats eat" titleSub="and how much" titleNote="data from 2026" />
```

| Field | What it means |
| --- | --- |
| `title` | the title, required |
| `titleTag` | a short label before the title, e.g. `1.1` or `a1` |
| `titleSub` | a subtitle, clearly smaller than the title; inline content only (text, `<strong>`, `<em>`, `<code>`, `<svg>`) |
| `titleNote` | a short note on the title, text only; smaller than the subtitle |
| `titleSize` | the size of the whole heading, e.g. `"1.5rem"`; tag, title, subtitle and note scale together |
| `levelNesting` | the heading level, a whole number from 1 to 100; 2 by default |
| `titleBind` | an anchor link "#" next to the heading; off by default |
| `id` | your own anchor instead of the one made from the text |

Levels 1–6 give the `<h1>`–`<h6>` tags in an `<hgroup>`. From level 7 the heading is a `<span role="heading" aria-level="…">`, because HTML has only six levels.

## A heading with content

```tsx
<Section title="Feeding" collapsible collapsed footer="Source: the vet">
	<p>A cat eats twice a day.</p>
</Section>
```

| Field | What it means |
| --- | --- |
| `children` | the content under the heading |
| `as` | the container tag: `"section"` (default), `"article"`, `"aside"`, `"main"`, `"nav"` or `"div"` |
| `footer` | a footer in `<footer>`; works only with `children` |
| `collapsible` | the heading line folds and unfolds the content |
| `collapsed` | with `collapsible`: starts folded |
| `collapseNotFooter` | with `collapsible`: the footer stays visible when folded |
| `railGuide` | a vertical line next to the content and the footer |
| `railColor` | the colour of the line, e.g. `"var(--theme-accent)"` |
| `stickyDisabled` | this section does not stick its heading when scrolling |

Folding works without JavaScript, because it uses the [`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details) tag.

### When `section` and when `article`

- **`section`**: a chapter that makes sense only as a part of the page.
- **`article`**: a whole that can be taken out and shown on its own, e.g. a blog post.

## Sticky headings

With `StickyHeadings = true` in `ConfigTSXWEB.toml` (the default), a section's heading stays at the top of the window while its content is visible. `stickyDisabled` turns it off for one section; sections inside it still stick. See [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB).

## Anchors

The anchor is made from the label and the text: `titleTag="1.0"` and "Reading" give `#1.0-reading`. Two identical headings on a page get different anchors: the second ends with `-1`, the third with `-2`.

Changing the text changes the anchor. If others already link to it, fix it in `id`.

## CSS classes

You can adjust every part with your own class: `classHeader`, `classTitleTag`, `classTitle`, `classTitleSub`, `classTitleNote`, `classContainer`, `classFooter`, and `class` goes to the content block. The engine's classes start with `el-section-`, and colours and spacing come from variables in `theme.css`.

## Read on

- [Elements](https://github.com/mod-by-cis/tsx-web/wiki/Elements)
- [Headings `h1`–`h6` on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [What is HTML](https://github.com/mod-by-cis/tsx-web/wiki/What-is-HTML)
