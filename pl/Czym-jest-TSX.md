**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TSX)

TSX pozwala pisać znaczniki podobne do HTML **wewnątrz TypeScriptu**. Stąd pierwsza część nazwy 🌐️TSX-WEB.

```tsx
const imie = "Mruczek";
const kot = <p class="kot">Cześć, {imie}!</p>;
```

JSX to ta sama składnia w JavaScripcie, a TSX w TypeScripcie. Pliki kończą się na `.jsx` i `.tsx`.

## Co się z tym dzieje

Przeglądarka TSX nie rozumie. Przed uruchomieniem znaczniki stają się zwykłymi wywołaniami funkcji:

```js
const kot = jsx( "p", { class: "kot", children: [ "Cześć, ", imie, "!" ] } );
```

Funkcję `jsx` daje [Preact](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Preact). Mówi o tym wpis w `deno.json`:

```json
"jsx": "react-jsx",
"jsxImportSource": "preact"
```

`react-jsx` to nazwa sposobu zamiany, nie biblioteki. React nie jest tu używany.

## Pięć reguł

**1. W klamrach jest kod.**

```tsx
<p>Razem: {2 + 3}</p>
```

**2. Każdy znacznik trzeba zamknąć**, także pusty.

```tsx
<img src="/kot.png" alt="Kot" />
```

**3. Wynik ma jeden element na zewnątrz.** Gdy nie chcesz dodatkowego `<div>`, użyj pustego znacznika.

```tsx
<>
	<h1>Koty</h1>
	<p>Opis</p>
</>
```

**4. Warunek i lista to zwykły kod.**

```tsx
{zalogowany && <p>Witaj!</p>}
{koty.map( ( k ) => <li key={k.id}>{k.imie}</li> )}
```

`key` pomaga rozpoznać, który element listy jest który, gdy lista się zmienia.

**5. Wielka litera znaczy komponent.** `<karta>` to znacznik HTML, a `<Karta>` to Twoja funkcja.

```tsx
function Karta( { title }: { title: string } ) {
	return <h2>{title}</h2>;
}

<Karta title="Koty" />;
```

## Różnice, na które trafisz w poradnikach

Większość poradników jest o Reakcie. W Preact piszesz tak jak w HTML:

| React | Preact |
| --- | --- |
| `className` | `class` |
| `htmlFor` | `for` |
| `onChange` przy polu tekstowym | `onInput` |

## Dokumenty

- [JSX: opis składni](https://react.github.io/jsx/) i [jego repozytorium](https://github.com/react/jsx). Opisuje tylko zapis, nie znaczenie. JSX nie jest częścią JavaScriptu i przeglądarki nie mają go obsługiwać.
- [JSX w TypeScripcie](https://www.typescriptlang.org/docs/handbook/jsx.html): jak działają typy znaczników

## Czytaj dalej

- [Pisanie znaczników w JSX, po polsku](https://pl.react.dev/learn/writing-markup-with-jsx) i [po angielsku](https://react.dev/learn/writing-markup-with-jsx)
- [JavaScript w klamrach, po polsku](https://pl.react.dev/learn/javascript-in-jsx-with-curly-braces)
- [TypeScript z komponentami](https://react.dev/learn/typescript): o Reakcie, ale typowanie wygląda podobnie
- [TypeScript w Preact](https://preactjs.com/guide/v11/typescript)
