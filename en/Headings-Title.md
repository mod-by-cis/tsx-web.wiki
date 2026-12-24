[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Nagłówki-Title) · **English**

`Title`, `TitleSection` and `TitleArticle` were replaced by one element: [Section](https://github.com/mod-by-cis/tsx-web/wiki/Section-element).

| Before | Now |
| --- | --- |
| `import { Title } from "@cis/tsx-web/routes/bindtitle"` | `import { Section } from "@u/section"` |
| `<Title level="h1">About cats</Title>` | `<Section levelNesting={1} title="About cats" />` |
| `<TitleSection title="Feeding">…</TitleSection>` | `<Section title="Feeding">…</Section>` |
| `<TitleArticle title="About cats">…</TitleArticle>` | `<Section as="article" title="About cats">…</Section>` |
