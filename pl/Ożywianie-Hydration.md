**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Hydration)

Zwykła strona w 🌐️TSX-WEB to gotowy HTML z serwera. **Ożywianie** (po angielsku *hydration*) sprawia, że wybrany komponent zaczyna działać w przeglądarce: reaguje na kliknięcia, pisanie i ruch myszy. Kod reszty strony do przeglądarki nie trafia. Dlatego mówi się też o ożywianiu częściowym, *partial hydration*.

## Pierwszy ożywiany komponent

Plik `web/client/Licznik.hydration.tsx`:

```tsx
import { hydrate } from "@cis/tsx-web/page/hydration";
import { useState } from "preact/hooks";

function Licznik( { od }: { od: number } ) {
	const [ ile, ustaw ] = useState( od );
	return <button type="button" onClick={() => ustaw( ile + 1 )}>Kliknięto: {ile}</button>;
}

export default hydrate( import.meta.url, Licznik );
```

Na stronie używasz go jak zwykłego komponentu:

```tsx
import Licznik from "@/web/client/Licznik.hydration.tsx";

export default function Strona() {
	return <Licznik od={5} />;
}
```

## Trzy zasady

1. Plik kończy się na `.hydration.tsx` i leży w dowolnym miejscu projektu poza `web/assets/`.
2. Komponent eksportujesz przez `export default hydrate( import.meta.url, … )`.
3. Dane wejściowe muszą dać się zapisać jako JSON: liczby, napisy, listy, obiekty.

Funkcji w danych wejściowych nie przekażesz, bo serwer wysyła je do przeglądarki jako tekst.

## Co dzieje się po kolei

1. Serwer rysuje komponent do HTML. Widać go od razu, jeszcze bez JavaScriptu.
2. Przeglądarka pobiera kod komponentu, już zamieniony na JavaScript.
3. Preact podłącza kod do gotowego HTML. To się nazywa *hydration*.

## Treść w środku komponentu

Wyjątkiem od JSON jest `children`. Serwer zamienia je na HTML, a komponent tylko je pokazuje:

```tsx
<Zwijane>
	<p>Ten tekst powstał na serwerze.</p>
</Zwijane>
```

## Dane, których JSON nie uniesie

Trzeci argument `hydrate` działa na serwerze i zamienia dane wejściowe na takie, które da się zapisać jako JSON:

```tsx
export default hydrate( import.meta.url, Kalendarz, ( { dzien }: { dzien: Date } ) => ( { dzien: dzien.toISOString() } ) );
```

## Biblioteki w ożywianych komponentach

Ożywiany komponent może używać Preacta i tego, co wpiszesz do `browser-imports`: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#browser-imports). Wszystko, co importuje, trafia do przeglądarki, więc importuj tylko to, co potrzebne.

## Błąd w jednym komponencie

Każdy ożywiany komponent ożywa osobno, w granicy błędów. Gdy jeden rzuci błąd w przeglądarce albo jego moduł się nie wczyta:

- w jego miejscu zostaje HTML z serwera, tak jak bez JavaScriptu
- element dostaje atrybut `data-hydration-error` z treścią błędu
- błąd trafia do konsoli przeglądarki, a w `deno task dev` także do czerwonego panelu w prawym dolnym rogu strony
- pozostałe komponenty na stronie działają dalej

Nic nie trzeba włączać. Ta granica działa tylko w przeglądarce. Błąd przy rysowaniu na serwerze zatrzymuje całą stronę, chyba że to miejsce osłania `ErrorBoundary`.

## Osłona `ErrorBoundary`

Osłania wybrane miejsce strony. Gdy coś w środku rzuci błąd, wysypuje się tylko to miejsce, a reszta strony się rysuje:

```tsx
import { ErrorBoundary } from "@cis/tsx-web/page/error-boundary";

<ErrorBoundary name="wykres 3D">
	<Wykres3D />
</ErrorBoundary>
```

- działa na serwerze i w przeglądarce, także wewnątrz ożywianego komponentu
- w `deno task dev` w miejscu dzieci jest czerwona ramka z nazwą z `name` i komunikatem
- w `start` i `ghpages` to miejsce jest puste
- błąd zawsze trafia do terminala (serwer) albo konsoli (przeglądarka)

Silnik sam włącza w Preact `options.errorBoundaries`, bez którego `preact-render-to-string` nie łapie błędów na serwerze.

## Czytaj dalej

- [Przykłady ożywiania: canvas, three.js, SVG](https://github.com/mod-by-cis/tsx-web/wiki/Przykłady-ożywiania)
- [Czym są sygnały](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały)
- [Czym jest Preact](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Preact)
- [Hooki w Preact](https://preactjs.com/guide/v11/hooks)
