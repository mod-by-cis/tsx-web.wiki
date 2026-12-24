[Polski](https://github.com/mod-by-cis/tsx-web/wiki/Przykłady-ożywiania) · **English**

Four patterns for components that come alive in the browser. Each one is a single `.hydration.tsx` file, and a page uses it like an ordinary component. All four are checked in a browser.

The rule shared by all of them: the server draws what can be drawn without a browser (an empty `<canvas>`, a finished SVG), and drawing on the canvas and reacting to the user happen in `useEffect` and in event handlers. `useEffect` runs only in the browser.

## 1. Canvas with three.js

three.js is in the tsx-web library set. `init` writes it into `imports` in `deno.jsonc` and into `browser-imports` in `ConfigTSXWEB.toml`, so you add nothing. Another library from outside the set you add yourself in both places: [Settings](https://github.com/mod-by-cis/tsx-web/wiki/Settings-ConfigTSXWEB#browser-imports).

This example shows the mechanism itself. The ready-made element for a three scene is [`Canvas3D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#canvas3d-3d-canvas): it fits the size, runs the frame loop and cleans up.

The server draws only the `<canvas>`, and the scene is made in `useEffect`. The function returned from `useEffect` cleans up: it stops the animation and frees WebGL.

```tsx
import { useEffect, useRef } from "@cis/tsx-web/remap/preact/hooks";
import { hydrate } from "@cis/tsx-web/page/hydration";
import * as THREE from "three";

/** A spinning cube in three.js. The server draws an empty <canvas>; the scene is made only in the browser. */
function SpinningCube( { size = 300 }: { size?: number } ) {
	const canvas = useRef<HTMLCanvasElement>( null );
	useEffect( () => {
		// useEffect runs only in the browser, so WebGL never starts on the server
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
		// clean-up when the component goes away: stop the animation and free WebGL
		return () => {
			cancelAnimationFrame( frame );
			renderer.dispose();
		};
	}, [ size ] );
	return <canvas ref={canvas} width={size} height={size} />;
}

export default hydrate( import.meta.url, SpinningCube );
```

## 2. Canvas without a library

A plain 2D canvas needs no library. The slider changes the state, and a change of state draws the wave again.

```tsx
import { useEffect, useRef, useState } from "@cis/tsx-web/remap/preact/hooks";
import { hydrate } from "@cis/tsx-web/page/hydration";

/** A wave on <canvas> with no library; the slider changes its frequency. */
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
				frequency: {frequency}
				<input type="range" min={1} max={10} value={frequency} onInput={( e ) => setFrequency( Number( e.currentTarget.value ) )} />
			</label>
		</figure>
	);
}

export default hydrate( import.meta.url, CanvasWave );
```

## 3. SVG

SVG is plain JSX. The server draws the finished picture, so the page looks right even before it comes alive. In the browser a click adds a point.

```tsx
import { useState } from "@cis/tsx-web/remap/preact/hooks";
import { hydrate } from "@cis/tsx-web/page/hydration";

type Point = readonly [ x: number, y: number ];

/**
 * Points in SVG: a click adds a point, and a line joins them in order. SVG is plain JSX,
 * so the server draws the finished picture, and the browser only adds the reaction to clicks.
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
			<figcaption>points: {points.length} (click to add)</figcaption>
		</figure>
	);
}

export default hydrate( import.meta.url, SvgPoints );
```

## 4. SVG on canvas

A drawing described as SVG can be drawn on a canvas: SVG string → `Blob` → `Image` → `drawImage`. This is how, for example, a scene background gets onto a canvas, and the whole thing can be saved as PNG with `canvas.toDataURL()`.

```tsx
import { useEffect, useRef, useState } from "@cis/tsx-web/remap/preact/hooks";
import { hydrate } from "@cis/tsx-web/page/hydration";

/** SVG text of a star with `arms` arms; the same string can be saved to an .svg file. */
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
 * SVG drawn on <canvas>: SVG string → image (Image) → drawImage. Useful when a drawing made in SVG
 * has to go onto a canvas, e.g. as a scene background or to be saved as PNG (canvas.toDataURL()).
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
			<button type="button" onClick={() => setArms( arms === 12 ? 3 : arms + 1 )}>arms: {arms}</button>
		</figure>
	);
}

export default hydrate( import.meta.url, SvgOnCanvas );
```

## A page with all four

The files are in `code/examples/`, and the page is in `web/routes/examples/index.tsx`.

```tsx
import CanvasWave from "@/code/examples/CanvasWave.hydration.tsx";
import SpinningCube from "@/code/examples/SpinningCube.hydration.tsx";
import SvgOnCanvas from "@/code/examples/SvgOnCanvas.hydration.tsx";
import SvgPoints from "@/code/examples/SvgPoints.hydration.tsx";

export const title = "Hydration examples";

export default function ExamplesPage() {
	return (
		<main>
			<h1>Hydration examples</h1>
			<h2>1. Canvas with three.js</h2>
			<SpinningCube size={300} />
			<h2>2. Canvas without a library</h2>
			<CanvasWave />
			<h2>3. SVG</h2>
			<SvgPoints start={[ [ 40, 150 ], [ 120, 60 ], [ 200, 120 ] ]} />
			<h2>4. SVG on canvas</h2>
			<SvgOnCanvas size={200} />
		</main>
	);
}
```

Inputs go to the browser as JSON, so give numbers, strings, lists and objects, not functions: [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration).

## A bigger example: the starter

The [example project (starter)](https://github.com/mod-by-cis/tsx-web/wiki/Example-project-starter) has the page `web/routes/elements/Cockpit-and-Canvas3D`: a [`Cockpit`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#cockpit-view-with-drawers) with drawers, a three scene in [`Canvas3D`](https://github.com/mod-by-cis/tsx-web/wiki/Elements#canvas3d-3d-canvas) and [3D view controls](https://github.com/mod-by-cis/tsx-web/wiki/View-controls#3d-view-cd3) with the `offMov` and `offRot` locks.

## Read on

- [Hydration](https://github.com/mod-by-cis/tsx-web/wiki/Hydration)
- [First site](https://github.com/mod-by-cis/tsx-web/wiki/First-site)
- [What is Preact](https://github.com/mod-by-cis/tsx-web/wiki/What-is-Preact)
