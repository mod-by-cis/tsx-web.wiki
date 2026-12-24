**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Headings-Title)

`Title`, `TitleSection` i `TitleArticle` zastąpił jeden element: [Sekcja (Section)](https://github.com/mod-by-cis/tsx-web/wiki/Sekcja-Section).

| Dawniej | Teraz |
| --- | --- |
| `import { Title } from "@cis/tsx-web/routes/bindtitle"` | `import { Section } from "@u/section"` |
| `<Title level="h1">O kotach</Title>` | `<Section levelNesting={1} title="O kotach" />` |
| `<TitleSection title="Karmienie">…</TitleSection>` | `<Section title="Karmienie">…</Section>` |
| `<TitleArticle title="O kotach">…</TitleArticle>` | `<Section as="article" title="O kotach">…</Section>` |
