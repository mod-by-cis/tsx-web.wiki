**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Elements)

Elementy to nowe znaczniki HTML z paczki. Są w dwóch grupach:

| Grupa | Skrót | Gdzie działa |
| --- | --- | --- |
| `elements/universal/` | `@u/` | wszędzie: na serwerze i w ożywianym komponencie (`*.hydration.tsx`) |
| `elements/hydration/` | `@h/` | tylko w ożywianym komponencie; na serwerze rysuje pusty kontener |

W grupie `universal/`: `Section`, `Table`, `P`, `HrefList`, `Cockpit`, `Button`, `Label`, `Input`, `Checkbox`, `Slider`, `Stick`, `Knob`. W grupie `hydration/`: `Canvas3D`, `Canvas2D`, `Svg2D`.

Każdy element ma własny CSS. Trafia on tylko na strony, które go używają. Kolory, tła i zaokrąglenia element bierze ze zmiennych w `theme.css`, więc zmienisz je w `:root` swojego `web/assets/styles.css`. Klasy elementów mają postać `el-<element>-<rola>`.

Dwa elementy mają własne strony: [Sekcja (Section)](https://github.com/mod-by-cis/tsx-web/wiki/Sekcja-Section) i [Tabela (Table)](https://github.com/mod-by-cis/tsx-web/wiki/Tabela-Table).

## `P`: akapit

```tsx
import { P } from "@u/p";

<P sizeText="1.1rem" sizeIndent="2em">Akapit z wcięciem.</P>
<P noindent>Akapit bez wcięcia.</P>
```

| Pole | Co znaczy |
| --- | --- |
| `children` | treść akapitu |
| `noindent` | bez wcięcia pierwszego wiersza |
| `sizeText` | wielkość tekstu: `rem`, `em` albo `px` |
| `sizeIndent` | wielkość wcięcia: `rem`, `em` albo `px` |

## `HrefList`: stopka z linkami

Cienka stopka z linkami przyklejona do dołu okna.

```tsx
import { HrefList } from "@u/href-list";

<HrefList items={[ { name: "GitHub", href: "https://github.com/mod-by-cis/tsx-web" } ]} />
```

## `Cockpit`: widok z szufladami

Szkielet widoku roboczego: ciało (`body`), szuflady po czterech stronach i modale. Cockpit nie ma własnego stanu. To, czy szuflada jest otwarta, jak jest szeroka i który modal widać, podaje miejsce użycia. W ożywianym komponencie stan trzyma komponent, a zmianę szerokości szuflady Cockpit zgłasza przez `onResize`.

```tsx
import { Cockpit } from "@u/cockpit";

<Cockpit
	axisMode="RowCol"
	fill
	defaultKeepMounted
	body={<canvas />}
	left={[ { id: "ustawienia", open: panelOtwarty, size: `${szerokosc}px`, resize: { enabled: true }, content: <Ustawienia /> } ]}
	onResize={( _strona, _szuflada, px ) => setSzerokosc( px )}
/>
```

| Pole | Co znaczy |
| --- | --- |
| `body` | główna zawartość, np. canvas albo svg |
| `axisMode` | układ: `"ColRow"`, `"RowCol"`, `"ColRowReversed"` albo `"RowColReversed"` |
| `fill` | wypełnia rodzica |
| `defaultKeepMounted` | zamknięte szuflady zostają w dokumencie (ukryte), żeby ich zawartość zachowała stan |
| `top`, `bottom`, `left`, `right` | zwykła treść (zawsze widoczna) albo lista szuflad |
| `resize` | uchwyty zmiany rozmiaru dla wybranych stron |
| `overlay` | szuflady obok ciała czy nad nim: `"never"` (domyślnie), `"narrow"`, `"always"` |
| `drawerOrder` | kolejność szuflad z jednej strony: `"as-given"` (domyślnie), `"reverse"`, `"stack"` |
| `modals` | okna nad całym Cockpitem |
| `onResize` | woła się w trakcie przeciągania uchwytu, z nowym rozmiarem w pikselach |

Jedna szuflada ma `content` i `open`, a do tego opcjonalnie `id`, `keepMounted`, `size`, `resize`, `order` i `class`. `size` to szerokość szuflady bocznej albo wysokość górnej i dolnej, np. `"18rem"`. `size: "content"` daje szufladę tak dużą jak jej treść, najwyżej połowę Cockpitu.

## `Button`: przycisk

```tsx
import { Button } from "@u/button";

<Button variant="primary" onClick={zapisz}>Zapisz</Button>
<Button pressed={siatka} onClick={() => setSiatka( !siatka )}>Siatka</Button>
```

| Pole | Co znaczy |
| --- | --- |
| `variant` | `"default"` (domyślnie), `"primary"`, `"ghost"` |
| `pressed` | przełącznik: `true` to wciśnięty; bez tego pola zwykły przycisk |
| `size` | `"sm"` albo `"md"` (domyślnie) |
| `block` | cała szerokość rodzica, treść rozłożona na boki |
| `onClick`, `title`, `disabled`, `type`, `class` | jak w zwykłym `<button>` |

## `Label`: podpis

Podpis kontrolki albo wartości, z odczytem po prawej.

```tsx
import { Label } from "@u/label";

<Label for="jasnosc" value="88%">Jasność</Label>
```

Z `for` podpis to `<label>` wskazujący kontrolkę o tym `id`.

## `Input`: pole

Pole tekstowe albo liczbowe.

```tsx
import { Input } from "@u/input";

<Input type="number" value={kat} min={0} max={360} step={1} onChange={( w ) => setKat( Number( w ) )} />
```

| Pole | Co znaczy |
| --- | --- |
| `type` | `"text"` albo `"number"` |
| `value` | wartość |
| `onInput` | każda zmiana w trakcie pisania |
| `onChange` | zatwierdzenie: Enter albo wyjście z pola |
| `min`, `max`, `step` | zakres i krok liczby; `step: "any"` to dowolna dokładność |
| `size`, `align`, `mono` | wielkość, wyrównanie tekstu, czcionka o stałej szerokości |
| `label` | opis dla czytników ekranu, gdy nie ma `<label>` |

## `Checkbox`: pole wyboru

```tsx
import { Checkbox } from "@u/checkbox";

<Checkbox checked={osie} onChange={setOsie}>Pokaż osie</Checkbox>
```

Opis stoi po lewej. Bez `children` jest samo pole.

## `Slider`: suwak

Suwak z podpisem, odczytem, polem liczbowym i jednostką.

```tsx
import { Slider } from "@u/slider";

<Slider label="Obrót" value={kat} min={-180} max={180} step={1} layout="row" field unit="°" onInput={setKat} />
```

| Pole | Co znaczy |
| --- | --- |
| `value`, `min`, `max`, `step` | wymagane |
| `onInput` | zmiana w trakcie przesuwania |
| `label` | podpis |
| `layout` | `"stack"` (domyślnie): odczyt `readout` po prawej od podpisu; `"row"`: pole liczbowe za suwakiem |
| `field`, `fieldValue`, `fieldMin`, `fieldMax`, `onField` | pole liczbowe w układzie `"row"` |
| `unit` | jednostka za polem, np. `"°"` albo `"%"` |

## `Stick`: kółko ruchu

Wygląd kółka ruchu: obwód z 24 znacznikami kierunków i gałka. Element nie ma własnego stanu. Położenie gałki podajesz w `thumb`, a wychylenie i puszczenie element zgłasza. Wartości pasują wprost do `Stick2D` z [kontroli widoku 2D](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#kółko-ruchu-stick2d).

```tsx
import { Stick } from "@u/stick";

<Stick thumb={gałka} onTilt={( dx, dy, r ) => stick.tilt( dx, dy, r )} onRelease={() => stick.release()} />
```

| Pole | Co znaczy |
| --- | --- |
| `thumb` | położenie gałki `[x, y]` jako ułamek zasięgu, od -1 do 1, y w górę; bez niego gałka w środku |
| `onTilt` | wychylenie: wskaźnik względem środka w pikselach (dx w prawo, dy w dół) i zasięg gałki w pikselach |
| `onRelease` | puszczenie |
| `title`, `disabled`, `class` | podpowiedź, wyłączenie, klasy |

Średnicę ustawia zmienna `--stick-size` z `theme.css`.

## `Knob`: pokrętło

Wygląd pokrętła: tarcza z 24 zatrzaskami co π/12 i wskaźnik. Element nie ma własnego stanu. Obrót wskaźnika podajesz w `angle`, a ruch element zgłasza. Wartości pasują wprost do `Knob2D` z [kontroli widoku 2D](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#pokrętło-obrotu-knob2d).

```tsx
import { Knob } from "@u/knob";

<Knob angle={piRadians( rot_cp )} onGrab={( dx, dy ) => knob.grab( dx, dy )} onTurn={( dx, dy ) => knob.turn( dx, dy )} onRelease={() => knob.release()}>
	{piText( rot_cp )}
</Knob>
```

| Pole | Co znaczy |
| --- | --- |
| `angle` | obrót wskaźnika w radianach, przeciwnie do wskazówek zegara; 0 to wskaźnik w górę |
| `onGrab`, `onTurn` | chwycenie i obracanie: wskaźnik względem środka w pikselach (dx w prawo, dy w dół) |
| `onRelease` | puszczenie |
| `children` | napis w środku, np. bieżący kąt |
| `title`, `disabled`, `class` | podpowiedź, wyłączenie, klasy |

Średnicę ustawia zmienna `--knob-size` z `theme.css`.

## `Canvas2D`: płótno 2D

Płótno z kontekstem 2D (`CanvasRenderingContext2D`). Działa w ożywianym komponencie; na serwerze rysuje puste pudełko o rozmiarze rodzica. Rysunek tworzy funkcja `create`: dostaje kontekst i płótno, a zwraca widok z metodami `render( czas )`, `resize( szerokość, wysokość )` i `dispose()`.

```tsx
import { Canvas2D } from "@h/canvas-2d";

<Canvas2D create={( ctx, canvas ) => ( {
	render: () => ctx.fillRect( 10, 10, 50, 50 ),
	resize: () => {},
	dispose: () => {},
} )}>
	<p>Ta przeglądarka nie obsługuje płótna.</p>
</Canvas2D>
```

Element sam:

- dopasowuje rozmiar płótna do rodzica i ostrość do ekranu (`devicePixelRatio`, najwyżej `maxPixelRatio`, domyślnie 2)
- przed każdą klatką czyści płótno i ustawia przekształcenie tak, że `render` rysuje w pikselach CSS
- woła `render` w każdej klatce, ale tylko gdy płótno jest na ekranie i karta jest widoczna
- woła `dispose`, gdy element znika
- pokazuje `children`, gdy płótno 2D nie działa

Z [widokiem 2D](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#widok-2d-cd2) w `render`: `ctx.transform( ...view.transform( szerokość, wysokość ) )`.

Kolory motywu są zapisane jako `light-dark(…)`, a tego płótno nie rozumie. Przykład w starterze przepuszcza każdą zmienną przez `color` pomocniczego elementu i czyta wynik jako `rgb(…)`.

## `Svg2D`: SVG z widokiem 2D

`<svg>` na całą powierzchnię rodzica. Działa w ożywianym komponencie; na serwerze rysuje puste pudełko, bo przekształcenie zależy od rozmiaru, który zna dopiero przeglądarka.

```tsx
import { Svg2D } from "@h/svg-2d";

<Svg2D view={view} attach={( svg ) => { const p = new Pointer2D( svg, view, off ); return () => p.dispose(); }}>
	<circle r={1} />
</Svg2D>
```

| Pole | Co znaczy |
| --- | --- |
| `view` | widok: `transform( szerokość, wysokość )` i `listen( słuchacz )`; wystarczy `View2D` |
| `children` | rysunek w układzie rysunku (y w górę), w `<g transform="matrix(…)">` |
| `overlay` | warstwa nad rysunkiem w pikselach ekranu: funkcja `( matrix, szerokość, wysokość )` |
| `attach` | podłączenie do gotowego `<svg>`, np. `Pointer2D`; zwraca sprzątanie |
| `title`, `class` | opis dla czytników ekranu, klasy |

Po każdej zmianie widoku element rysuje rysunek od nowa. Napis w rysunku jest odbity, bo oś y idzie w górę; wyprostuje go `transform="scale(1 -1)"` w miejscu napisu. Napis, który ma stać prosto niezależnie od obrotu, rysuj w `overlay`.

## `Canvas3D`: płótno 3D

Płótno WebGL dla sceny [three.js](https://threejs.org). Działa w ożywianym komponencie. Na serwerze rysuje puste pudełko o rozmiarze rodzica, więc układ strony nie skacze.

Paczka nie importuje three. Projekt podaje swój moduł (`three={THREE}`), więc na stronie jest jedna kopia. Scenę tworzy funkcja `create`. Dostaje gotowy `WebGLRenderer` i płótno, a zwraca widok z trzema metodami: `render( czas )`, `resize( szerokość, wysokość )` i `dispose()`.

```tsx
import * as THREE from "three";
import { Canvas3D } from "@h/canvas-3d";

<Canvas3D three={THREE} create={( renderer, canvas ) => new MojaScena( renderer, canvas )}>
	<p>Ta przeglądarka nie obsługuje WebGL.</p>
</Canvas3D>
```

Element sam:

- dopasowuje rozmiar płótna do rodzica i ostrość do ekranu (`devicePixelRatio`, najwyżej `maxPixelRatio`, domyślnie 2)
- woła `render` w każdej klatce, ale tylko gdy płótno jest na ekranie i karta jest widoczna
- woła `dispose` i zwalnia renderer, gdy element znika
- pokazuje `children`, gdy WebGL nie działa

three jest w zestawie bibliotek tsx-web: `init` wpisuje go do `imports` i do `browser-imports`. Kamerę obsługują [kontrole widoku 3D](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#widok-3d-cd3).

## Czytaj dalej

- [Co można importować](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować)
- [Kontrole widoku](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku)
- [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration)
