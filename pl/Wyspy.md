**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Islands)

Zwykła strona w TSX-WEB to gotowy HTML z serwera. **Wyspa** to jej fragment, który ożywa w przeglądarce: reaguje na kliknięcia, pisanie i ruch myszy. Kod reszty strony do przeglądarki nie trafia.

## Pierwsza wyspa

Plik `site/client/Licznik.island.tsx`:

```tsx
import { island } from "@cis/tsx-web/island";
import { useState } from "preact/hooks";

function Licznik( { od }: { od: number } ) {
	const [ ile, ustaw ] = useState( od );
	return <button type="button" onClick={() => ustaw( ile + 1 )}>Kliknięto: {ile}</button>;
}

export default island( import.meta.url, Licznik );
```

Na stronie używasz jej jak zwykłego komponentu:

```tsx
import Licznik from "@/site/client/Licznik.island.tsx";

export default function Strona() {
	return <Licznik od={5} />;
}
```

## Trzy zasady

1. Plik leży w `site/client/` i kończy się na `.island.tsx`.
2. Komponent eksportujesz przez `export default island( import.meta.url, … )`.
3. Dane wejściowe muszą dać się zapisać jako JSON: liczby, napisy, listy, obiekty.

Funkcji w danych wejściowych nie przekażesz, bo serwer wysyła je do przeglądarki jako tekst.

## Co dzieje się po kolei

1. Serwer rysuje wyspę do HTML. Widać ją od razu, jeszcze bez JavaScriptu.
2. Przeglądarka pobiera kod wyspy, już zamieniony na JavaScript.
3. Preact podłącza kod do gotowego HTML. To się nazywa *hydration*.

## Treść w środku wyspy

Wyjątkiem od JSON jest `children`. Serwer zamienia je na HTML, a wyspa tylko je pokazuje:

```tsx
<Zwijane>
	<p>Ten tekst powstał na serwerze.</p>
</Zwijane>
```

## Dane, których JSON nie uniesie

Trzeci argument `island` działa na serwerze i zamienia dane wejściowe na takie, które da się zapisać jako JSON:

```tsx
export default island( import.meta.url, Kalendarz, ( { dzien }: { dzien: Date } ) => ( { dzien: dzien.toISOString() } ) );
```

## Biblioteki w wyspach

Wyspa może używać Preacta i tego, co wpiszesz do `browser-imports`: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#browser-imports). Wszystko, co wyspa importuje, trafia do przeglądarki, więc importuj tylko to, co potrzebne.

## Czytaj dalej

- [Czym są sygnały](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały)
- [Czym jest Preact](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Preact)
- [Hooki w Preact](https://preactjs.com/guide/v11/hooks)
