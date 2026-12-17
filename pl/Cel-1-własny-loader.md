**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Goal-1-our-own-loader)

Przeglądarka rozumie JavaScript. Ty piszesz w TypeScript i TSX. **Loader** to część, która zamienia jedno na drugie, gdy strona się uruchamia.

## Co dokładnie robi

Wchodzi:

```tsx
function Licznik( { od }: { od: number } ) {
	return <b>{od}</b>;
}
```

Wychodzi:

```js
import { jsx as _jsx } from "preact/jsx-runtime";
function Licznik( { od } ) {
	return _jsx( "b", { children: od } );
}
```

Trzy czynności:

1. usuwa typy, np. `: { od: number }`
2. zamienia znaczniki TSX na zwykłe wywołania funkcji
3. dopisuje mapę źródeł, dzięki której narzędzia w przeglądarce pokazują Twój oryginalny plik

Loader **nie sprawdza typów**. Od tego jest edytor i `deno check`.

## Droga do celu

| Etap | Loader | Czego wymaga |
| --- | --- | --- |
| teraz, dla wygody | `"@deno/loader with node:fs"` | modułów `node:` wbudowanych w Deno |
| teraz, jako plomba | `"loader without node"` | TypeScriptu 7, np. z rozszerzenia VS Code |
| cel | **tsx-web loader** | niczego |

Własny loader zajmie miejsce TypeScriptu 7 pod tą samą nazwą `"loader without node"`. Projekty, które jej używają, nic nie zmienią.

## Czego własny loader nie potrzebuje

To ważne ułatwienie. Zamiana kodu to **tekst na wejściu, tekst na wyjściu**. Pliki czyta silnik, a loader dostaje gotowy tekst. Sam WASM nie musi więc sięgać do dysku, sieci ani systemu.

Dzisiejszy `@deno/loader` też jest napisany w Rust i też jest w WASM. Modułów `node:` potrzebuje dlatego, że **sam czyta pliki**. Gdy odczyt zostanie po naszej stronie, ten powód znika.

## Z czego można skorzystać

Nie trzeba pisać parsera od zera. Istnieją gotowe biblioteki w Rust:

| Biblioteka | Co to jest |
| --- | --- |
| [Oxc](https://oxc.rs/) | parser i transformer JavaScriptu, TypeScriptu i JSX; [kod](https://github.com/oxc-project/oxc) |
| [SWC](https://swc.rs/) | to samo zadanie, starszy projekt; [kod](https://github.com/swc-project/swc) |
| [deno_ast](https://github.com/denoland/deno_ast) | nakładka na SWC, której używa samo Deno |

Połączenie Rust z JavaScriptem robi [wasm-bindgen](https://wasm-bindgen.github.io/wasm-bindgen/): przekazuje napisy i obiekty, a nie tylko liczby.

## Możliwy krok pośredni

TypeScript 7.1 przynosi próbną paczkę z kompilatorem w jednym pliku **`tsc.wasm`** ([ogłoszenie wersji RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)). Uruchamia się go przez [WASI](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-WASI), bez osobnego programu dla każdego systemu.

Mógłby zastąpić `tsc.exe`, zanim powstanie własny loader. Na razie to wersja eksperymentalna i w TSX-WEB jeszcze jej nie próbowano.

## Gdzie jest to w kodzie

- [`core/engine/loader-select.ts`](https://github.com/mod-by-cis/tsx-web/blob/main/core/engine/loader-select.ts): wybór loadera i opis, co loader ma przyjąć i zwrócić
- [`core/engine/loader-without-node.ts`](https://github.com/mod-by-cis/tsx-web/blob/main/core/engine/loader-without-node.ts): miejsce, które zajmie własny loader
- [`core/engine/loader-with-node.ts`](https://github.com/mod-by-cis/tsx-web/blob/main/core/engine/loader-with-node.ts): obecny loader domyślny

## Czytaj dalej

- [Cel 2: niezależność od środowiska](https://github.com/mod-by-cis/tsx-web/wiki/Cel-2-niezależność-od-środowiska)
- [Czym jest TSX](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX)
