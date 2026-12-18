**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/First-site)

Ta strona prowadzi od pustego folderu do gotowej strony w internecie. Każdy krok to jedno polecenie albo jeden plik.

## 1. Nowy projekt

```sh
deno run -A --reload jsr:@cis/tsx-web@0.1.0-rc.1 init moja-strona
cd moja-strona
deno task dev
```

`init` zadaje dziesięć pytań; na każde wystarczy Enter. Szczegóły: [Nowy projekt](https://github.com/mod-by-cis/tsx-web/wiki/Nowy-projekt). Serwer wypisze adres, zwykle `http://localhost:8000/`.

## 2. Pierwsza zmiana

Otwórz `web/routes/index.tsx`, zmień tekst i zapisz. Strona w przeglądarce przeładuje się sama.

## 3. Nowa strona

```sh
deno run -A jsr:@cis/tsx-web new page koty
```

Powstaje `web/routes/koty/index.tsx` i pusty `web/routes/koty/index.css`. Folder to adres, więc strona jest pod `/koty`. Styl z `index.css` działa tylko na tej stronie.

## 4. Miejsce w nawigacji

Dopisz w `web/routes/koty/index.tsx`:

```tsx
import { RoutesGuide } from "@cis/tsx-web/routes/guidebar";

export const title = "Koty";
export const guide = RoutesGuide( { pos: "B", name: "Koty" } );
```

`title` to tytuł karty przeglądarki, a `guide` to miejsce w pasku nawigacji: [Nawigacja (RoutesGuide)](https://github.com/mod-by-cis/tsx-web/wiki/Nawigacja-RoutesGuide).

## 5. Rama dla kilku stron

```sh
deno run -A jsr:@cis/tsx-web new layout koty
```

`web/routes/koty/_layout.tsx` otacza stronę `/koty` i wszystkie strony pod nią. Ramy nakładają się od zewnętrznej (`web/routes/_layout.tsx`) do wewnętrznej.

## 6. Własne części

```sh
deno run -A jsr:@cis/tsx-web new element code/Karta
deno run -A jsr:@cis/tsx-web new fragment code/Stopka
```

- element to nowy znacznik HTML, np. `<Karta>…</Karta>`
- fragment to gotowy kawałek strony, np. stopka

Części możesz trzymać w dowolnym folderze poza `web/assets/`. Silnik rozpoznaje je po końcówce nazwy: [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu).

## 7. Kod i wzory

```tsx
import { tec } from "@cis/tsx-web/pipes/tec";
import { tex } from "@cis/tsx-web/pipes/tex";

<p>Zmienna {tec( "ts" )`const x = 1;`} i wzór {tex`\pi r^2`}</p>
```

To są rury: [Kod (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec), [Wzory (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex).

## 8. Coś, co reaguje na użytkownika

```sh
deno run -A jsr:@cis/tsx-web new hydration code/Licznik
```

Plik `.hydration.tsx` ożywa w przeglądarce: [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration). Cztery większe przykłady, z `<canvas>` i SVG: [Przykłady ożywiania](https://github.com/mod-by-cis/tsx-web/wiki/Przykłady-ożywiania).

## 9. Stan wspólny dla kilku stron

```sh
deno run -A jsr:@cis/tsx-web new state koty
```

`web/routes/koty/_state.ts` trzyma sygnały, których wartość przetrwa przejście z `/koty` na `/koty/czarne` i z powrotem.

## 10. Sprawdzanie

| Polecenie | Co daje |
| --- | --- |
| `deno run -A jsr:@cis/tsx-web routes` | mapa stron w terminalu |
| `deno run -A jsr:@cis/tsx-web doctor` | wszystkie sprawdzenia bez uruchamiania serwera |
| adres `/__parts` w `deno task dev` | wszystkie części z podglądem |

Gdy coś się zepsuje w `deno task dev`, błąd widać na stronie. Miejsce, które może zawieść, osłoń `ErrorBoundary`: [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration#osłona-errorboundary).

## 11. Publikacja

```sh
deno task ghpages
```

W `dist/` powstają zwykłe pliki HTML, CSS i JavaScript, gotowe na GitHub Pages: [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia).

## Czytaj dalej

- [Polecenia](https://github.com/mod-by-cis/tsx-web/wiki/Polecenia)
- [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu)
- [Przykłady ożywiania](https://github.com/mod-by-cis/tsx-web/wiki/Przykłady-ożywiania)
