**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-you-can-import)

Z paczki `@cis/tsx-web` importujesz gotowe części. Każda ma własny adres, więc strona dostaje tylko to, czego używa.

## Silnik

| Adres | Co daje | Strona |
| --- | --- | --- |
| `@cis/tsx-web` | `start` | [Plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy) |
| `@cis/tsx-web/routes/guidebar` | `RoutesGuide`, `RoutesCluster` | [Nawigacja (RoutesGuide)](https://github.com/mod-by-cis/tsx-web/wiki/Nawigacja-RoutesGuide) |
| `@cis/tsx-web/page/hydration` | `hydrate` | [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration) |
| `@cis/tsx-web/page/state` | `sessionState` | [Pliki projektu](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu#stan-gałęzi-_statets) |
| `@cis/tsx-web/page/error-boundary` | `ErrorBoundary` | [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration#osłona-errorboundary) |
| `@cis/tsx-web/page/class-names` | `cx`: łączy nazwy klas CSS, pomija puste | |

## Części ze skrótem

`init` dopisuje do `deno.jsonc` cztery skróty. Każdy obejmuje jedną grupę części:

| Skrót | Pełny adres | Co to jest |
| --- | --- | --- |
| `@u/` | `@cis/tsx-web/elements/universal/` | elementy, które działają wszędzie: na serwerze i w ożywianym komponencie |
| `@h/` | `@cis/tsx-web/elements/hydration/` | elementy, które działają tylko w ożywianym komponencie |
| `@p/` | `@cis/tsx-web/pipes/` | rury: kod i wzory |
| `@c/` | `@cis/tsx-web/controls/` | kontrole widoku 2D i 3D |

`@u/section` i `@cis/tsx-web/elements/universal/section` to ten sam plik. Silnik rozpoznaje oba zapisy.

| Skrót | Co daje | Strona |
| --- | --- | --- |
| `@u/section` | `Section` | [Sekcja (Section)](https://github.com/mod-by-cis/tsx-web/wiki/Sekcja-Section) |
| `@u/table` | `Table`, `Box`, `Row`, `Col`, `repeat` | [Tabela (Table)](https://github.com/mod-by-cis/tsx-web/wiki/Tabela-Table) |
| `@u/p` | `P` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#p-akapit) |
| `@u/href-list` | `HrefList` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#hreflist-stopka-z-linkami) |
| `@u/cockpit` | `Cockpit` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#cockpit-widok-z-szufladami) |
| `@u/button` | `Button` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#button-przycisk) |
| `@u/label` | `Label` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#label-podpis) |
| `@u/input` | `Input` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#input-pole) |
| `@u/checkbox` | `Checkbox` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#checkbox-pole-wyboru) |
| `@u/slider` | `Slider` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#slider-suwak) |
| `@u/stick` | `Stick` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#stick-kółko-ruchu) |
| `@u/knob` | `Knob` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#knob-pokrętło) |
| `@h/canvas-3d` | `Canvas3D` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#canvas3d-płótno-3d) |
| `@h/canvas-2d` | `Canvas2D` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#canvas2d-płótno-2d) |
| `@h/svg-2d` | `Svg2D` | [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#svg2d-svg-z-widokiem-2d) |
| `@p/tec` | `tec`, `tecs`, `Tec` | [Kod (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) |
| `@p/tex` | `tex`, `texBlock`, `Tex` | [Wzory (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex) |
| `@c/pointer-off` | `PointerOff` | [Kontrole widoku](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#blokady-offmov-i-offrot) |
| `@c/d2/names`, `@c/d2/pi-fraction`, `@c/d2/view`, `@c/d2/stick`, `@c/d2/knob`, `@c/d2/pointer` | widok 2D | [Kontrole widoku](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#widok-2d-cd2) |
| `@c/d3/names`, `@c/d3/view`, `@c/d3/pointer` | widok 3D | [Kontrole widoku](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#widok-3d-cd3) |

Początek adresu mówi, czym jest dana część:

- `routes`: adresy i nawigacja
- `page`: ożywianie, stan i pomocnicze funkcje strony
- `elements`: nowe znaczniki HTML, opcjonalne
- `pipes`: rury, czyli szablony z tagiem (`` tec`…` ``, `` tec( "ts" )`…` ``) dla kodu i wzorów; są w każdym projekcie. Zobacz [Czym jest rura](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu#czym-jest-rura-pipe)
- `controls`: przesuwanie, obrót i przybliżanie widoku, bez wyglądu

## `@cis/tsx-web` czy `jsr:@cis/tsx-web`

To ta sama paczka.

- `jsr:@cis/tsx-web` to **pełny adres**. Działa wszędzie, także w terminalu.
- `@cis/tsx-web` to **skrót**. Działa w projekcie, bo `deno.jsonc` mówi, co znaczy:

```jsonc
"imports": {
	"@cis/tsx-web": "jsr:@cis/tsx-web@^0.1.3-beta.7",
	"@u/": "jsr:/@cis/tsx-web@^0.1.3-beta.7/elements/universal/",
	"@h/": "jsr:/@cis/tsx-web@^0.1.3-beta.7/elements/hydration/",
	"@p/": "jsr:/@cis/tsx-web@^0.1.3-beta.7/pipes/",
	"@c/": "jsr:/@cis/tsx-web@^0.1.3-beta.7/controls/"
}
```

Skróty grup mają adres `jsr:/` z ukośnikiem. Bez niego Deno nie złoży przedrostka z resztą adresu.

W plikach strony używaj skrótów. Wersję zmieniasz wtedy w jednym miejscu. Szerzej: [Skąd importować](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować).

## Co wolno w ożywianych komponentach

Kod ożywianego komponentu działa w przeglądarce, więc nie każdy import ma tam sens.

| Adres | Strona | Ożywiany komponent |
| --- | --- | --- |
| `/page/hydration`, `/page/state`, `/page/error-boundary`, `/page/class-names` | tak | tak |
| `@u/…`, `@p/tec` | tak | tak |
| `@h/…` | tak: na serwerze rysuje pusty kontener | tak |
| `@c/…` | tak, ale `Pointer2D` i `Pointer3D` słuchają myszy i dotyku, więc działają dopiero w przeglądarce | tak |
| `@p/tex` | tak | nie: wzory powstają na serwerze |
| `/routes/guidebar` | tak | nie: nawigacja powstaje na serwerze |

## Style

Części mają własny CSS. Trafia on tylko na strony, które ich używają. Nie trzeba go nigdzie dołączać.

## Przykład strony

```tsx
import { RoutesGuide } from "@cis/tsx-web/routes/guidebar";
import { tec } from "@p/tec";
import { Section } from "@u/section";

export const title = "O kotach";
export const guide = RoutesGuide( { pos: "B", name: "Koty" } );

export default function OKotach() {
	return (
		<main class="page">
			<Section levelNesting={1} title="O kotach">
				<p>Kot w kodzie: {tec`const kot = "Mruczek";`}</p>
			</Section>
		</main>
	);
}
```
