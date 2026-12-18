[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Nagłówki-Title) · **English**

Three elements for headings. Each makes an **anchor** by itself: an address of that place on the page, e.g. `/cats#about-cats`.

```tsx
import { Title } from "@cis/tsx-web/routes/bindtitle";
import { TitleArticle, TitleSection } from "@cis/tsx-web/elements/title";
```

## `Title`: just a heading

```tsx
<Title level="h1">About cats</Title>
<Title prefix="1.1" size="1.5rem">What cats eat</Title>
```

| Field | Meaning | Default |
| --- | --- | --- |
| `level` | `h1` to `h6` | `h2` |
| `prefix` | a number or sign before the text | none |
| `size` | size, e.g. `"1.5rem"` | by level |
| `id` | your own anchor | from the text |
| `prefixClass`, `textClass` | your own CSS classes | none |

## `TitleSection`: a heading with content

```tsx
<TitleSection title="Feeding" collapsible collapsed>
	<p>Twice a day.</p>
</TitleSection>
```

It gives a `<section>` element. With `collapsible` the part can be folded, and with `collapsed` it starts folded. It works without JavaScript, because it uses the [`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details) element.

## `TitleArticle`: a separate article

```tsx
<TitleArticle title="About cats">
	<p>The domestic cat…</p>
</TitleArticle>
```

It gives an `<article>` element.

## When `section`, when `article`

- **`section`**: a chapter that makes sense only as part of the page.
- **`article`**: a whole that could be taken out and shown separately, e.g. a blog post.

In `TitleSection` and `TitleArticle` you give the heading text in `title`, and its look in `titleLevel` and `titleSize`.

## Anchors

The anchor comes from the text: "About cats" gives `#about-cats`. Two identical headings on one page get different anchors: the second ends with `-1`, the third with `-2`.

Changing the text changes the anchor. If others already link to it, fix it with `id`.

## Read on

- [Headings `h1`–`h6` on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [What is HTML](https://github.com/mod-by-cis/tsx-web/wiki/What-is-HTML)
