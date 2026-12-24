**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Hydration-examples)

Cztery wzory komponentów, które ożywają w przeglądarce. Każdy to jeden plik `.hydration.tsx`, a strona używa go jak zwykłego komponentu. Wszystkie cztery są sprawdzone w przeglądarce.

Zasada wspólna dla wszystkich: serwer rysuje to, co da się narysować bez przeglądarki (pusty `<canvas>`, gotowe SVG), a rysowanie na kanwie i reakcje na użytkownika dzieją się w `useEffect` i w obsłudze zdarzeń. `useEffect` działa tylko w przeglądarce.

## 1. Canvas z three.js

three.js jest w zestawie bibliotek tsx-web. `init` wpisuje go do `imports` w `deno.jsonc` i do `browser-imports` w `ConfigTSXWEB.toml`, więc nic nie musisz dopisywać. Inną bibliotekę spoza zestawu dopisujesz sam w obu tych miejscach: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#browser-imports).

Ten przykład pokazuje sam mechanizm. Gotowy element do sceny three to [`Canvas3D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#canvas3d-płótno-3d): sam dopasowuje rozmiar, prowadzi pętlę klatek i sprząta.

Serwer rysuje sam `<canvas>`, a scena powstaje w `useEffect`. Funkcja zwracana z `useEffect` sprząta: zatrzymuje animację i zwalnia WebGL.

```tsx
import { useEffect, useRef } from "@cis/tsx-web/remap/preact/hooks";
import { hydrate } from "@cis/tsx-web/page/hydration";
import * as THREE from "three";

/** Obracający się sześcian w three.js. Serwer rysuje pusty <canvas>, a scena powstaje dopiero w przeglądarce. */
function SpinningCube( { size = 300 }: { size?: number } ) {
	const canvas = useRef<HTMLCanvasElement>( null );
	useEffect( () => {
		// useEffect działa tylko w przeglądarce, więc WebGL nie uruchamia się na serwerze
		if ( canvas.current === null ) return;
		const renderer = new THREE.WebGLRenderer( { canvas: canvas.current, antialias: true } );
		renderer.setSize( size, size );
		const scene = new THREE.Scene();
		const camera = new THREE.PerspectiveCamera( 50, 1, 0.1, 100 );
		camera.position.z = 3;
		const cube = new THREE.Mesh( new THREE.BoxGeometry( 1, 1, 1 ), new THREE.MeshNormalMaterial() );
		scene.add( cube );
		let frame = 0;
		const draw = () => {
			cube.rotation.x += 0.01;
			cube.rotation.y += 0.02;
			renderer.render( scene, camera );
			frame = requestAnimationFrame( draw );
		};
		draw();
		// sprzątanie, gdy komponent znika: zatrzymaj animację i zwolnij WebGL
		return () => {
			cancelAnimationFrame( frame );
			renderer.dispose();
		};
	}, [ size ] );
	return <canvas ref={canvas} width={size} height={size} />;
}

export default hydrate( import.meta.url, SpinningCube );
```

## 2. Canvas bez biblioteki

Do zwykłej kanwy 2D nie trzeba żadnej biblioteki. Suwak zmienia stan, a zmiana stanu rysuje falę od nowa.

```tsx
import { useEffect, useRef, useState } from "@cis/tsx-web/remap/preact/hooks";
import { hydrate } from "@cis/tsx-web/page/hydration";

/** Fala na <canvas> bez żadnej biblioteki; suwak zmienia jej częstotliwość. */
function CanvasWave( { width = 400, height = 150 }: { width?: number; height?: number } ) {
	const canvas = useRef<HTMLCanvasElement>( null );
	const [ frequency, setFrequency ] = useState( 3 );
	useEffect( () => {
		const context = canvas.current?.getContext( "2d" );
		if ( !context ) return;
		let frame = 0;
		const draw = ( time: number ) => {
			context.clearRect( 0, 0, width, height );
			context.beginPath();
			for ( let x = 0; x <= width; x++ ) {
				const y = height / 2 + Math.sin( ( x / width ) * frequency * 2 * Math.PI + time / 300 ) * ( height / 3 );
				if ( x === 0 ) context.moveTo( x, y );
				else context.lineTo( x, y );
			}
			context.strokeStyle = "#2563eb";
			context.lineWidth = 2;
			context.stroke();
			frame = requestAnimationFrame( draw );
		};
		frame = requestAnimationFrame( draw );
		return () => cancelAnimationFrame( frame );
	}, [ frequency, width, height ] );
	return (
		<figure>
			<canvas ref={canvas} width={width} height={height} />
			<label>
				częstotliwość: {frequency}
				<input type="range" min={1} max={10} value={frequency} onInput={( e ) => setFrequency( Number( e.currentTarget.value ) )} />
			</label>
		</figure>
	);
}

export default hydrate( import.meta.url, CanvasWave );
```

## 3. SVG

SVG to zwykły JSX. Serwer rysuje gotowy obrazek, więc strona wygląda dobrze także przed ożywieniem. W przeglądarce kliknięcie dodaje punkt.

```tsx
import { useState } from "@cis/tsx-web/remap/preact/hooks";
import { hydrate } from "@cis/tsx-web/page/hydration";

type Point = readonly [ x: number, y: number ];

/**
 * Punkty w SVG: kliknięcie dodaje punkt, a linia łączy je po kolei. SVG to zwykły JSX,
 * więc serwer rysuje gotowy obrazek, a przeglądarka tylko dodaje reakcję na kliknięcia.
 */
function SvgPoints( { start }: { start: readonly Point[] } ) {
	const [ points, setPoints ] = useState<readonly Point[]>( start );
	const add = ( event: MouseEvent ) => {
		const svg = event.currentTarget as SVGSVGElement;
		const box = svg.getBoundingClientRect();
		setPoints( [ ...points, [ Math.round( event.clientX - box.left ), Math.round( event.clientY - box.top ) ] ] );
	};
	return (
		<figure>
			<svg width={400} height={200} viewBox="0 0 400 200" onClick={add} style="border:1px solid #ccc;cursor:crosshair">
				<polyline points={points.map( ( [ x, y ] ) => `${x},${y}` ).join( " " )} fill="none" stroke="#16a34a" stroke-width={2} />
				{points.map( ( [ x, y ] ) => <circle key={`${x},${y}`} cx={x} cy={y} r={5} fill="#16a34a" /> )}
			</svg>
			<figcaption>punktów: {points.length} (kliknij, żeby dodać)</figcaption>
		</figure>
	);
}

export default hydrate( import.meta.url, SvgPoints );
```

## 4. SVG na canvas

Rysunek opisany jako SVG można narysować na kanwie: napis SVG → `Blob` → `Image` → `drawImage`. Tak trafia na kanwę np. tło sceny, a całość da się zapisać jako PNG przez `canvas.toDataURL()`.

```tsx
import { useEffect, useRef, useState } from "@cis/tsx-web/remap/preact/hooks";
import { hydrate } from "@cis/tsx-web/page/hydration";

/** Tekst SVG z gwiazdą o `arms` ramionach; ten sam napis można zapisać do pliku .svg. */
function starSvg( arms: number, size: number ): string {
	const points = Array.from( { length: arms * 2 }, ( _, i ) => {
		const radius = i % 2 === 0 ? size * 0.45 : size * 0.2;
		const angle = ( Math.PI * i ) / arms - Math.PI / 2;
		return `${size / 2 + radius * Math.cos( angle )},${size / 2 + radius * Math.sin( angle )}`;
	} );
	return `<svg xmlns="http://www.w3.org/2000/svg" width="${size}" height="${size}"><polygon points="${
		points.join( " " )
	}" fill="#f59e0b" stroke="#92400e" stroke-width="3"/></svg>`;
}

/**
 * SVG narysowane na <canvas>: napis SVG → obraz (Image) → drawImage. Przydaje się, gdy rysunek z SVG
 * ma trafić do kanwy, np. jako tło sceny albo do zapisania jako PNG (canvas.toDataURL()).
 */
function SvgOnCanvas( { size = 200 }: { size?: number } ) {
	const canvas = useRef<HTMLCanvasElement>( null );
	const [ arms, setArms ] = useState( 5 );
	useEffect( () => {
		const context = canvas.current?.getContext( "2d" );
		if ( !context ) return;
		const url = URL.createObjectURL( new Blob( [ starSvg( arms, size ) ], { type: "image/svg+xml" } ) );
		const image = new Image();
		image.onload = () => {
			context.clearRect( 0, 0, size, size );
			context.drawImage( image, 0, 0 );
			URL.revokeObjectURL( url );
		};
		image.src = url;
	}, [ arms, size ] );
	return (
		<figure>
			<canvas ref={canvas} width={size} height={size} />
			<button type="button" onClick={() => setArms( arms === 12 ? 3 : arms + 1 )}>ramion: {arms}</button>
		</figure>
	);
}

export default hydrate( import.meta.url, SvgOnCanvas );
```

## Strona z wszystkimi czterema

Pliki leżą w `code/examples/`, a strona w `web/routes/examples/index.tsx`.

```tsx
import CanvasWave from "@/code/examples/CanvasWave.hydration.tsx";
import SpinningCube from "@/code/examples/SpinningCube.hydration.tsx";
import SvgOnCanvas from "@/code/examples/SvgOnCanvas.hydration.tsx";
import SvgPoints from "@/code/examples/SvgPoints.hydration.tsx";

export const title = "Przykłady ożywiania";

export default function ExamplesPage() {
	return (
		<main>
			<h1>Przykłady ożywiania</h1>
			<h2>1. Canvas z three.js</h2>
			<SpinningCube size={300} />
			<h2>2. Canvas bez biblioteki</h2>
			<CanvasWave />
			<h2>3. SVG</h2>
			<SvgPoints start={[ [ 40, 150 ], [ 120, 60 ], [ 200, 120 ] ]} />
			<h2>4. SVG na canvas</h2>
			<SvgOnCanvas size={200} />
		</main>
	);
}
```

Dane wejściowe przechodzą do przeglądarki jako JSON, więc podawaj liczby, napisy, listy i obiekty, a nie funkcje: [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration).

## Większy przykład: starter

[Przykładowy projekt (starter)](https://github.com/mod-by-cis/tsx-web/wiki/Przykładowy-projekt-starter) ma stronę `web/routes/elements/Cockpit-and-Canvas3D`: [`Cockpit`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#cockpit-widok-z-szufladami) z szufladami, scena three w [`Canvas3D`](https://github.com/mod-by-cis/tsx-web/wiki/Elementy#canvas3d-płótno-3d) i [kontrole widoku 3D](https://github.com/mod-by-cis/tsx-web/wiki/Kontrole-widoku#widok-3d-cd3) z blokadami `offMov` i `offRot`.

## Czytaj dalej

- [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration)
- [Pierwsza strona](https://github.com/mod-by-cis/tsx-web/wiki/Pierwsza-strona)
- [Czym jest Preact](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-Preact)
