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
- plik `_cluster.ts` nazywa grupę nawigacji, która nie ma własnej strony: [Nawigacja](https://github.com/mod-by-cis/tsx-web/wiki/Nawigacja-RoutesGuide#grupa-bez-strony-_clusterts)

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
| `.pipe.tsx`, `.pipes.tsx` | rury: szablony z tagiem, jak [Tec](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) i [Tex](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex) |
| `.fragment.tsx`, `.fragments.tsx` | gotowe fragmenty strony |

Plik `.css` o tej samej nazwie trafia tylko na strony, które używają tego komponentu. Komponent może mieć też dodatkowe arkusze z wyróżnikiem w nazwie, np. `Karta.ciemna.element.css` obok `Karta.element.tsx`.

Plik części może eksportować `preview`, czyli funkcję zwracającą przykład użycia. W `deno task dev` strona `/__parts` pokazuje wszystkie części i rysuje ich podgląd:

```tsx
export const preview = () => <Karta>przykładowa treść</Karta>;
```

### Czym jest rura (pipe)

Rura to rodzaj makra: pozwala uzyskać coś, pisząc coś innego, albo opisując to w jakimś języku. Na przykład wzór zapisany w LaTeX zamienia się w narysowany wzór (robi to KaTeX). Podobnie kod programu, wpisany jako zwykły tekst, staje się pokolorowanym blokiem kodu (robi to highlight.js).

Rura to nie dowolny komponent. Zapisuje się ją zawsze jako **szablon z tagiem** (ang. *tagged template*, mechanizm samego JavaScriptu) w jednej z dwóch postaci:

| Postać | Przykład |
| --- | --- |
| `` tag`treść` `` | `` tec`const x = 1;` ``, `` tex`a^2 + b^2` ``, `` texBlock`…` `` |
| `` tag( parametry… )`treść` `` | `` tec( "ts" )`const x = 1;` ``, `` tecs( "ts" )`…` `` |
| każda z nich, ze wstawkami `${…}` | `` tec( "ts" )`const x = ${2 + 3};` `` daje `const x = 5;` |

Treść między odwrotnymi apostrofami jest w dowolnym wybranym języku: TypeScript, LaTeX albo innym. Rura zamienia ją na fragment strony.

W treści mogą być wstawki `${…}`. To zwykły JavaScript: liczy się przed rurą, a wynik wchodzi do treści jako tekst. Tak wstawisz do kodu albo wzoru wartość ze zmiennej, np. `` tex`r = ${promien}` ``. Gdy w Tec potrzebujesz dosłownego `${`, napisz `\${`. Plik `.pipe.tsx` może obok rury eksportować komponent, który ją rysuje (jak `Tec` i `Tex`), ale wejściem rury jest zawsze szablon z tagiem. Komponent, który przyjmuje tylko właściwości i dzieci, to element (`.element.tsx`).

## Kto wygrywa w CSS

```
reset  <  shell  <  element  <  fragment  <  layout  <  route  <  styles.css
```

- `reset`: ujednolicenie różnic między przeglądarkami i zerowanie ich stylów; każdy z dwóch plików wyłączasz w [Ustawieniach](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#css-reset)
- `shell`: baza z silnika, zmienne motywu (`theme.css`) i nawigacja
- `element`: elementy, ożywiane komponenty i rury, także te z paczki
- `fragment`: fragmenty
- `layout`: ramy `_layout.css`
- `route`: `index.css` strony

Dalsza warstwa wygrywa z wcześniejszą. Więcej: [Czym jest CSS](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-CSS).
