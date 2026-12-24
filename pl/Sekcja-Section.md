**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Section-element)

`Section` to nagłówek, a pod nim opcjonalna treść i stopka. Zastępuje dawne `Title`, `TitleSection` i `TitleArticle`.

```tsx
import { Section } from "@u/section";
```

## Sam nagłówek

Bez `children` `Section` daje samą grupę nagłówka, bez kontenera i bez stopki:

```tsx
<Section levelNesting={1} title="O kotach" />
<Section titleTag="1.1" title="Co jedzą koty" titleSub="i ile" titleNote="dane z 2026 roku" />
```

| Pole | Co znaczy |
| --- | --- |
| `title` | tytuł, wymagany |
| `titleTag` | krótkie oznaczenie przed tytułem, np. `1.1` albo `a1` |
| `titleSub` | podtytuł, wyraźnie mniejszy od tytułu; tylko treść w linii (tekst, `<strong>`, `<em>`, `<code>`, `<svg>`) |
| `titleNote` | krótkie wyjaśnienie tytułu, sam tekst; mniejsze od podtytułu |
| `titleSize` | wielkość całego nagłówka, np. `"1.5rem"`; tag, tytuł, podtytuł i wyjaśnienie skalują się razem |
| `levelNesting` | poziom nagłówka, liczba całkowita od 1 do 100; domyślnie 2 |
| `titleBind` | link kotwicy „#” przy nagłówku; domyślnie wyłączony |
| `id` | własna kotwica zamiast tej z tekstu |

Poziomy 1–6 dają znaczniki `<h1>`–`<h6>` w `<hgroup>`. Od poziomu 7 nagłówek to `<span role="heading" aria-level="…">`, bo HTML ma tylko sześć poziomów.

## Nagłówek z treścią

```tsx
<Section title="Karmienie" collapsible collapsed footer="Źródło: weterynarz">
	<p>Kot je dwa razy dziennie.</p>
</Section>
```

| Pole | Co znaczy |
| --- | --- |
| `children` | treść pod nagłówkiem |
| `as` | znacznik kontenera: `"section"` (domyślnie), `"article"`, `"aside"`, `"main"`, `"nav"` albo `"div"` |
| `footer` | stopka w `<footer>`; działa tylko z `children` |
| `collapsible` | linia nagłówka zwija i rozwija treść |
| `collapsed` | przy `collapsible`: start zwinięty |
| `collapseNotFooter` | przy `collapsible`: stopka zostaje widoczna po zwinięciu |
| `railGuide` | pionowa kreska przy treści i stopce |
| `railColor` | kolor kreski, np. `"var(--theme-accent)"` |
| `stickyDisabled` | ta sekcja nie przykleja nagłówka przy przewijaniu |

Zwijanie działa bez JavaScriptu, bo używa znacznika [`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details).

### Kiedy `section`, a kiedy `article`

- **`section`**: rozdział, który ma sens tylko jako część strony.
- **`article`**: całość, którą można wyjąć i pokazać osobno, np. wpis na blogu.

## Przyklejone nagłówki

Gdy w `ConfigTSXWEB.toml` jest `StickyHeadings = true` (tak jest domyślnie), nagłówek sekcji zostaje u góry okna, dopóki widać jej treść. Pojedynczą sekcję wyłącza `stickyDisabled`; sekcje w jej środku dalej się przyklejają. Zobacz [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB).

## Kotwice

Kotwica powstaje z oznaczenia i tekstu: `titleTag="1.0"` i „Lektura” dają `#1.0-lektura`. Dwa takie same nagłówki na stronie dostają różne kotwice: druga ma na końcu `-1`, trzecia `-2`.

Zmiana tekstu zmienia kotwicę. Jeśli inni już do niej linkują, ustaw ją na stałe w `id`.

## Klasy CSS

Każdą część można dopasować własną klasą: `classHeader`, `classTitleTag`, `classTitle`, `classTitleSub`, `classTitleNote`, `classContainer`, `classFooter`, a `class` dostaje blok treści. Klasy silnika zaczynają się od `el-section-`, a kolory i odstępy biorą ze zmiennych w `theme.css`.

## Czytaj dalej

- [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy)
- [Nagłówki `h1`–`h6` w MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [Czym jest HTML](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-HTML)
