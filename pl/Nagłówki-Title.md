**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Headings-Title)

Trzy elementy do nagłówków. Każdy sam robi **kotwicę**, czyli adres do tego miejsca na stronie, np. `/koty#o-kotach`.

```tsx
import { Title } from "@cis/tsx-web/routes/bindtitle";
import { TitleArticle, TitleSection } from "@cis/tsx-web/elements/title";
```

## `Title`: sam nagłówek

```tsx
<Title level="h1">O kotach</Title>
<Title prefix="1.1" size="1.5rem">Co jedzą koty</Title>
```

| Pole | Co znaczy | Domyślnie |
| --- | --- | --- |
| `level` | `h1` do `h6` | `h2` |
| `prefix` | numer albo znak przed tekstem | brak |
| `size` | wielkość, np. `"1.5rem"` | według poziomu |
| `id` | własna kotwica | z tekstu |
| `prefixClass`, `textClass` | własne klasy CSS | brak |

## `TitleSection`: nagłówek z treścią

```tsx
<TitleSection title="Karmienie" collapsible collapsed>
	<p>Dwa razy dziennie.</p>
</TitleSection>
```

Daje znacznik `<section>`. Z `collapsible` część da się zwinąć, a z `collapsed` jest zwinięta na początku. Działa bez JavaScriptu, bo używa znacznika [`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details).

## `TitleArticle`: osobny artykuł

```tsx
<TitleArticle title="O kotach">
	<p>Kot domowy…</p>
</TitleArticle>
```

Daje znacznik `<article>`.

## Kiedy `section`, a kiedy `article`

- **`section`**: rozdział, który ma sens tylko jako część strony.
- **`article`**: całość, którą można wyjąć i pokazać osobno, np. wpis na blogu.

W `TitleSection` i `TitleArticle` tekst nagłówka podajesz w `title`, a jego wygląd w `titleLevel` i `titleSize`.

## Kotwice

Kotwica powstaje z tekstu: „O kotach” daje `#o-kotach`. Dwa takie same nagłówki na stronie dostają różne kotwice: druga ma na końcu `-1`, trzecia `-2`.

Zmiana tekstu zmienia kotwicę. Jeśli inni już do niej linkują, ustaw ją na stałe w `id`.

## Czytaj dalej

- [Nagłówki `h1`–`h6` w MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [Czym jest HTML](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-HTML)
