**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-CSS)

CSS opisuje **wygląd strony**: kolory, czcionki, odstępy, układ.

```css
.karta {
	padding: 1rem;
	border: 1px solid silver;

	& h2 {
		color: darkgreen;
	}
}
```

- `.karta` to **selektor**: których elementów to dotyczy
- `padding: 1rem` to **deklaracja**: co ma się zmienić
- `& h2` to zagnieżdżenie: nagłówki wewnątrz karty

## W 🌐️TSX-WEB

Plik `.css` kładziesz obok pliku `.tsx`, z tą samą nazwą. 🌐️TSX-WEB dołączy go sam i tylko tam, gdzie jest potrzebny:

| Plik | Gdzie działa |
| --- | --- |
| `web/routes/koty/index.css` | tylko strona `/koty` |
| `Karta.element.css` obok `Karta.element.tsx` | strony, które używają tego elementu |
| `web/routes/koty/_layout.css` | strona `/koty` i strony pod nią |
| `web/assets/styles.css` | wszystkie strony |

### Warstwy, czyli kto wygrywa

Gdy dwie reguły mówią co innego, zwykle trzeba liczyć, która jest „silniejsza”. 🌐️TSX-WEB używa **warstw** (`@layer`), więc kolejność jest prosta:

```
silnik  <  elementy  <  fragmenty  <  ramy  <  strona  <  styles.css
```

Dalsza wygrywa z wcześniejszą. Twój `styles.css` wygrywa ze wszystkim. Szczegóły: [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu).

Do układania części strony jest gotowa [Tabela (Table)](https://github.com/mod-by-cis/tsx-web/wiki/Tabela-Table), oparta na siatce CSS.

## Standard

Nie ma „CSS 4”. Po CSS 2 język podzielono na osobne części, zwane modułami: kolory, siatka, warstwy. Każda rozwija się we własnym tempie.

Raz na jakiś czas W3C ogłasza, które części są już gotowe do używania. Najnowsze zestawienie to [CSS Snapshot 2026](https://www.w3.org/TR/css-2026/) z czerwca 2026. Jest pisane głównie dla twórców przeglądarek, ale dobrze pokazuje całość.

## Czy przeglądarki już to umieją

- [Can I use](https://caniuse.com/): wpisujesz nazwę i widzisz wersje przeglądarek
- [Baseline](https://web.dev/baseline): znak, że coś działa we wszystkich głównych przeglądarkach

## Czytaj dalej

- [CSS w W3C, po polsku](https://www.w3.org/Style/CSS/Overview.pl.html): nowości i wprowadzenie; samo tłumaczenie jest starsze
- [Spis właściwości CSS, MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [Warstwy `@layer`, MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@layer)
- [Siatka CSS, MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout)
- [Flexbox, MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout)
