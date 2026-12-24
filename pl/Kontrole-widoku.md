**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/View-controls)

Kontrole widoku przesuwają, obracają i przybliżają widok. Nie zależą od tego, co widok pokazuje. Ważne jest tylko, czy widok jest 2D, czy 3D.

Kontrole to same pliki `.ts`, bez wyglądu: handlery do podpięcia pod suwaki, przyciski, kółka i blokady. Wygląd dają elementy, np. [`Slider`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#slider-suwak), [`Button`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#button-przycisk), [`Stick`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#stick-kółko-ruchu) i [`Knob`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#knob-pokrętło), a rysunek [`Svg2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#svg2d-svg-z-widokiem-2d) albo [`Canvas2D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#canvas2d-płótno-2d). Ustawienia 2D i 3D są od siebie niezależne.

Skrót w importach: `@c/`, np. `@c/d2/view`. Kontrole działają w [ożywianym komponencie](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration).

## Blokady `offMov` i `offRot`

```ts
import { PointerOff } from "@c/pointer-off";

const off = new PointerOff();
off.toggle( "offRot" ); // przycisk blokady obrotu
```

| Blokada | Co wyłącza |
| --- | --- |
| `offMov` | przesuwanie i zoom myszą i dotykiem |
| `offRot` | obrót myszą i dotykiem |

Blokada wyłącza tylko reakcję na mysz i dotyk. Suwaki, przyciski i kółka działają dalej.

`PointerOff` ma `read()`, `set( klucz, wartość )`, `toggle( klucz )` i `listen( słuchacz )`.

## Widok 3D: `@c/d3/`

Kamera krąży wokół środka sceny. Liczenie jest na three: projekt podaje swój moduł.

```ts
import * as THREE from "three";
import { View3D } from "@c/d3/view";
import { Pointer3D } from "@c/d3/pointer";

const view = new View3D( THREE, camera, { position: [ 4.2, 3.3, 5.2 ], pov_axper: 42 } );
view.set( "rot_axver", 30 ); // suwak obrotu wokół osi pionowej ekranu
view.set( "mov_axper", 2 ); // dwa razy bliżej
const pointer = new Pointer3D( canvas, view, off );
// przy sprzątaniu: pointer.dispose();
```

### Osie ekranu

| Oś | Od |
| --- | --- |
| `axver` | axis vertical: pionowa oś ekranu |
| `axhor` | axis horizontal: pozioma oś ekranu |
| `axper` | axis perspective: oś w głąb ekranu |

### Nastawy

| Nastawa | Co robi |
| --- | --- |
| `rot_axver`, `rot_axhor`, `rot_axper` | rotation: obrót wokół osi ekranu, w stopniach |
| `mov_axver`, `mov_axhor` | movement: przesunięcie wzdłuż osi ekranu |
| `mov_axper` | movement wzdłuż `axper`: zbliżanie się i oddalanie, to nie osobny zoom |
| `pov_axper` | point of view: siła perspektywy, kąt widzenia |

`View3D` ma `read()` (wartości wszystkich nastaw), `set( nastawa, wartość )`, `reset()` i `listen( słuchacz )`. Obroty liczą się od tego, co widać teraz.

### Mysz i dotyk: `Pointer3D`

- jeden palec albo lewy przycisk: obrót `rot_axver`, `rot_axhor`; blokuje go `offRot`
- dwa palce albo prawy przycisk: przesunięcie `mov_axhor`, `mov_axver`
- rozsunięcie dwóch palców i rolka: `mov_axper`
- przesunięcie i `mov_axper` blokuje `offMov`

## Widok 2D: `@c/d2/`

Układ prawoskrętny: x w prawo, y w górę, kąty rosną przeciwnie do wskazówek zegara. Odwrócenie osi y z SVG i canvas zostaje w środku kodu (`View2D.transform`).

```ts
import { View2D } from "@c/d2/view";
import { Pointer2D } from "@c/d2/pointer";

const view = new View2D( 40 ); // 40 pikseli ekranu na jednostkę rysunku
view.step( [ "yy", 1 ], 20 ); // krok kamery o 20 pikseli w kierunku mov_yy dodatnim
view.zoomStep( 1 ); // przycisk „+”
const [ a, b, c, d, e, f ] = view.transform( width, height ); // np. ctx.setTransform( a, b, c, d, e, f )
const pointer = new Pointer2D( canvas, view, off );
```

### 12 osi ruchu

Osie są co π/12. Każda ma dwa kierunki: dodatni to kąt w [0, π), ujemny w [π, 2π).

| Oś | Dodatni | Ujemny |
| --- | --- | --- |
| `mov_xx` | 0 | π |
| `mov_xw` | π/12 | 13π/12 |
| `mov_wx` | π/6 | 7π/6 |
| `mov_ww` | π/4 | 5π/4 |
| `mov_wy` | π/3 | 4π/3 |
| `mov_yw` | 5π/12 | 17π/12 |
| `mov_yy` | π/2 | 3π/2 |
| `mov_yv` | 7π/12 | 19π/12 |
| `mov_vy` | 2π/3 | 5π/3 |
| `mov_vv` | 3π/4 | 7π/4 |
| `mov_vx` | 5π/6 | 11π/6 |
| `mov_xv` | 11π/12 | 23π/12 |

Ruch to krok kamery od miejsca, w którym stoi teraz, w kierunku liczonym od środka kamery względem ekranu. Układ x/y rysunku i wcześniejsze kroki nie mają znaczenia.

### Obrót i zoom wokół środka kamery

| Nastawa | Co robi |
| --- | --- |
| `rot_cp` | center point: obrót wokół środka kamery; ułamek przy π zapisany jako `[licznik, mianownik]`, zatrzask co π/12 |
| `mov_cp` | zoom wokół środka kamery, skala logarytmiczna: powiększenie = 2^k; przyciski „+” i „−”, uszczypnięcie, rolka myszy |

Ułamki przy π liczą funkcje z `@c/d2/pi-fraction`: `piFraction`, `addPi`, `piRadians`, `piText`.

### Kółko ruchu: `Stick2D`

Wychylenie w jednym z 24 kierunków: wygrywa najbliższy, a w połowie między dwoma decyduje losowanie. Siła wychylenia to prędkość. Po puszczeniu kółko wraca na środek.

`Stick2D` ma `tilt( dx, dy, promień )`, `release()` i `frame( sekundy )`, a do narysowania kółka `direction` i `strength`.

### Pokrętło obrotu: `Knob2D`

Widok obraca się o tyle, o ile obrócisz pokrętło, z zatrzaskiem co π/12. `Knob2D` ma `grab`, `turn`, `release` i `steps`.

### Mysz i dotyk: `Pointer2D`

`Pointer2D` (tak samo `Pointer3D`) przyjmuje `HTMLElement` albo `SVGElement`, więc działa na `<canvas>` i na `<svg>`.


- przeciąganie: rysunek idzie za palcem albo myszą
- rolka i uszczypnięcie dwoma palcami: zoom `mov_cp`
- obrót dwoma palcami: `rot_cp`, z zatrzaskiem co π/12
- `offMov` blokuje przeciąganie i zoom, `offRot` obrót

## Przykład

Przykłady w [przykładowym projekcie](https://github.com/mod-by-cis/tsx-web/wiki/Przykładowy-projekt-starter):

- 2D: [SVG: róża wiatrów](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/SVG/) i [Canvas2D: graf](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Canvas2D/), z `Stick`, `Knob` i wspólnym paskiem widoku: [opis](https://github.com/mod-by-cis/tsx-web/wiki/Przykładowy-projekt-starter#wspólny-pasek-widoku-2d)
- 3D: pełny przykład z `Cockpit`, `Canvas3D` i kontrolami 3D na stronie [Cockpit & Canvas3D](https://mod-by-cis.github.io/tsx-web-demo-starter/elements/Cockpit-and-Canvas3D/) ([opis](https://github.com/mod-by-cis/tsx-web/wiki/Przykładowy-projekt-starter#strona-cockpit--canvas3d))

## Czytaj dalej

- [Elementy](https://github.com/mod-by-cis/tsx-web/wiki/Elementy)
- [Co można importować](https://github.com/mod-by-cis/tsx-web/wiki/Co-można-importować)
