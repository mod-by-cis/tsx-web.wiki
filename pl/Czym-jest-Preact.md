**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Preact)

Preact to mała biblioteka do budowania stron z **komponentów**. Komponent to funkcja, która dostaje dane i oddaje kawałek strony.

```tsx
function Powitanie( { imie }: { imie: string } ) {
	return <p>Cześć, {imie}!</p>;
}

<Powitanie imie="Ola" />;
<Powitanie imie="Jan" />;
```

Piszesz raz, używasz wiele razy.

## Preact a React

Komponenty pisze się tak samo jak w [React](https://react.dev/). Preact jest wielokrotnie mniejszy i bliższy przeglądarce: używa zwykłych zdarzeń i zwykłych nazw atrybutów, np. `class`. Pełna lista: [różnice względem Reacta](https://preactjs.com/guide/v11/differences-to-react).

## W 🌐️TSX-WEB

Preact pracuje w dwóch miejscach:

1. **Na serwerze** zamienia komponenty na HTML. Robi to `preact-render-to-string`.
2. **W przeglądarce** [ożywia](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration) wybrane komponenty: podłącza kliknięcia do gotowego HTML.

Komponent bez `hydrate` działa tylko na serwerze. `onClick` w nim nic nie zrobi.

## Hooki: pamięć komponentu

Ożywiany komponent może coś pamiętać:

```tsx
import { useState } from "preact/hooks";

function Przelacznik() {
	const [ wlaczone, ustaw ] = useState( false );
	return <button type="button" onClick={() => ustaw( !wlaczone )}>{wlaczone ? "tak" : "nie"}</button>;
}
```

| Hook | Do czego |
| --- | --- |
| `useState` | zapamiętana wartość; jej zmiana odświeża komponent |
| `useEffect` | zrób coś po pokazaniu, np. włącz zegar |
| `useRef` | dostęp do prawdziwego znacznika na stronie |
| `useMemo` | nie licz drugi raz tego samego |

Inny sposób na to samo to [sygnały](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały).

## Wersja

`init` wpisuje Preact 11.3.0 do `deno.json`. Wersję zmieniasz w trzech miejscach naraz:

```json
"preact": "https://esm.sh/preact@11.3.0",
"preact/": "https://esm.sh/preact@11.3.0/",
"preact-render-to-string": "https://esm.sh/preact-render-to-string@6.8.4?external=preact"
```

Dwie pierwsze linie muszą mieć **tę samą** wersję. Trzecia ma dopisek `?external=preact`: bierze wtedy Preacta z tych dwóch linii. Inaczej powstaną dwa egzemplarze i hooki przestaną działać (błąd `Cannot read properties of undefined (reading '__H')`). Preact 11 wymaga `preact-render-to-string` od 6.8.2.

## Czytaj dalej

- [Strona Preacta](https://preactjs.com/)
- [Samouczek w przeglądarce](https://preactjs.com/tutorial/)
- [Komponenty](https://preactjs.com/guide/v11/components) i [hooki](https://preactjs.com/guide/v11/hooks)
- [Zamiana na HTML na serwerze](https://preactjs.com/guide/v11/server-side-rendering)
- [React po polsku](https://pl.react.dev/learn): dobre objaśnienie samych komponentów
- [Kod Preacta](https://github.com/preactjs/preact)
