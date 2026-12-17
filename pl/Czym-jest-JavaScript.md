**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-JavaScript)

JavaScript to język programowania przeglądarek. Odpowiada za **zachowanie strony**: co się stanie po kliknięciu, jak odświeżyć dane bez przeładowania.

```js
const przycisk = document.querySelector( "button" );
przycisk.addEventListener( "click", () => {
	przycisk.textContent = "Kliknięto!";
} );
```

## Dwie części, które łatwo pomylić

- **Sam język**: zmienne, funkcje, listy, klasy. Opisuje go standard ECMAScript.
- **Web API**: to, co daje przeglądarka, np. `document` albo `fetch`. Opisują je inne standardy.

Dlatego ten sam język działa też na serwerze, w Deno i Ende. Nie ma tam tylko `document`, bo nie ma strony.

## W TSX-WEB

JavaScriptu nie piszesz wprost. Piszesz w [TypeScript](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TypeScript) i [TSX](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX), a przeglądarka dostaje gotowy JavaScript. Zamienia go loader: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader).

Z Twojego kodu do przeglądarki trafiają tylko [ożywiane komponenty](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration) i to, co importują. Resztę serwer zamienia na HTML. Oprócz tego każda strona dostaje kod startowy razem z Preactem.

## Moduły

Kod dzieli się na pliki, które biorą od siebie części przez `import` i `export`:

```js
import { h } from "preact";
export function powitanie() { … }
```

To **moduły ES**, zapisane w standardzie. Starszy sposób, `require()`, pochodzi z Node i TSX-WEB go nie używa.

## Standard

- [ECMA-262](https://262.ecma-international.org/): oficjalne wydania, nowe co roku w czerwcu
- [Wersja bieżąca](https://tc39.es/ecma262/): poprawiana na co dzień
- [Propozycje TC39](https://github.com/tc39/proposals): co może wejść do następnych wydań

Standard jest dla twórców silników. Do nauki lepszy jest MDN.

## Czytaj dalej

- [Przewodnik po JavaScripcie, MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [Nowoczesny podręcznik JavaScriptu po polsku](https://pl.javascript.info/)
- [Web API, MDN](https://developer.mozilla.org/en-US/docs/Web/API)
