**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Project-files)

Silnik rozpoznaje w projekcie dwa stałe foldery i pliki po końcówce nazwy. Ścieżki są liczone od folderu, w którym leży `start.ts`.

## Foldery stałe

```
web/
  routes/      strony; folder to adres
  assets/      pliki podawane bez zmian: obrazy, czcionki, styles.css
```

- `web/routes/koty/index.tsx` to strona `/koty`
- `web/routes/koty/index.css` działa tylko na tej stronie
- `web/assets/styles.css` działa na wszystkich stronach i wygrywa z każdym innym CSS
- folder w `web/routes/` zaczynający się od `_` nie jest adresem

## Rama gałęzi: `_layout.tsx`

Plik `_layout.tsx` w folderze trasy obejmuje stronę z tego folderu i wszystkie strony pod nią. Strona przychodzi jako `children`:

```tsx
export default function Rama( { children }: { children?: preact.ComponentChildren } ) {
	return <div class="dokumentacja">{children}</div>;
}
```

Ramy zagnieżdżają się: najpierw `web/routes/_layout.tsx`, potem ramy coraz głębszych folderów. Obok może leżeć `_layout.css`.

## Stan gałęzi: `_state.ts`

Plik `_state.ts` w folderze trasy trzyma [sygnały](https://github.com/mod-by-cis/tsx-web/wiki/Czym-są-sygnały) wspólne dla strony z tego folderu i stron pod nią. Wartość przetrwa przejście na inną stronę, bo leży w `sessionStorage`, do zamknięcia karty:

```ts
import { signal } from "@preact/signals";
import { sessionState } from "@cis/tsx-web/page/state";

export const myszy = sessionState( import.meta.url, "myszy", signal( 0 ) );
```

- wartość musi dać się zapisać jako JSON
- serwer rysuje wartość początkową, a przeglądarka po [ożywieniu](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration) pokazuje zapisaną
- strona spoza gałęzi nie może użyć tego pliku; serwer wtedy nie wystartuje

## Części: gdziekolwiek

Komponenty możesz trzymać, gdzie chcesz, poza `web/assets/`. Silnik znajduje je przez importy stron i ram, a rozpoznaje po końcówce nazwy:

| Końcówka | Co to jest |
| --- | --- |
| `.hydration.tsx` | komponent [ożywiany](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration) w przeglądarce |
| `.element.tsx`, `.elements.tsx` | elementy, czyli nowe znaczniki HTML |
| `.pipe.tsx`, `.pipes.tsx` | rozszerzenia składni, jak [Tec](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) i [Tex](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex) |
| `.fragment.tsx`, `.fragments.tsx` | gotowe fragmenty strony |

Plik `.css` o tej samej nazwie trafia tylko na strony, które używają tego komponentu.

## Kto wygrywa w CSS

```
shell  <  element  <  fragment  <  layout  <  route  <  styles.css
```

- `shell`: baza z silnika
- `element`: elementy, ożywiane komponenty i rozszerzenia
- `fragment`: fragmenty
- `layout`: ramy `_layout.css`
- `route`: `index.css` strony

Dalsza warstwa wygrywa z wcześniejszą. Więcej: [Czym jest CSS](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-CSS).
