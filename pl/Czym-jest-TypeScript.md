**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-is-TypeScript)

TypeScript to JavaScript z **typami**. Typ mówi, co może być w zmiennej: liczba, napis, lista, konkretny obiekt. Dzięki temu edytor znajduje błędy, zanim uruchomisz stronę.

```ts
function cena( sztuk: number, zaJedna: number ): string {
	return `${sztuk * zaJedna} zł`;
}

cena( "3", 10 ); // edytor podkreśla: napis zamiast liczby
```

Przeglądarka typów nie zna. Przed wysłaniem są usuwane i zostaje zwykły [JavaScript](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-JavaScript).

## Co to daje

- błędy widać podczas pisania
- edytor podpowiada nazwy pól i funkcji
- zmiana nazwy obejmuje cały projekt naraz
- typ jest opisem, który nigdy się nie starzeje

## TypeScript 7.0 i 7.1

Wersja 7 to duża zmiana: kompilator napisano od nowa jako **zwykły program** w języku Go. Wcześniej był skryptem dla Node.

| Wersja | Data | Co ważne |
| --- | --- | --- |
| 7.0 | lipiec 2026 | natywny program, około 10 razy szybszy; działa bez Node |
| 7.1 | wersja RC z 4 grudnia 2026 | znów można używać go z innych programów (API); próbny kompilator w WebAssembly |

Dla nas liczą się dwie rzeczy:

- **bez Node**: dlatego możliwy jest `loader = "loader without node"`
- **`tsc.wasm` w 7.1**: kompilator w jednym pliku dla wszystkich systemów, zob. [Cel 1](https://github.com/mod-by-cis/tsx-web/wiki/Cel-1-własny-loader#możliwy-krok-pośredni)

Ogłoszenie wersji 7.1 RC: [blog TypeScriptu](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/).

## W 🌐️TSX-WEB

- `.ts` to zwykły kod, `.tsx` to kod ze znacznikami: [Czym jest TSX](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TSX)
- strony i silnik uruchamia Deno, które samo usuwa typy
- kod ożywianych komponentów zamienia loader: [Ustawienia](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader)
- **serwer typów nie sprawdza**. Robi to edytor, a w całym projekcie polecenie `deno check`

W edytorze potrzebny jest [TypeScript 7 z rozszerzenia VS Code](https://github.com/mod-by-cis/tsx-web/wiki/Edytor-VS-Code).

## Pliki `.d.ts`

To same opisy typów, bez działającego kodu: [Definicje typów](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów).

## Czytaj dalej

- [TypeScript po polsku](https://www.typescriptlang.org/pl/): strona główna; podręcznik jest po angielsku
- [Dokumentacja](https://www.typescriptlang.org/docs/)
- [TypeScript w 5 minut](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html): dla osób, które znają JavaScript
- [Plac zabaw](https://www.typescriptlang.org/play/): piszesz w przeglądarce i od razu widzisz wynik
- [Kod TypeScriptu 7](https://github.com/microsoft/typescript-go)
