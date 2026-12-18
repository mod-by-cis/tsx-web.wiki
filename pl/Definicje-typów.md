**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/Type-definitions)

Folder `types/` zawiera **definicje typów**: pliki `.d.ts`, które opisują edytorowi, jakie funkcje istnieją, co przyjmują i co zwracają.

## Po co

Piszesz `Deno.readTextFile(` i edytor pokazuje, co wpisać w nawias, razem z opisem **po polsku**. Gdy podasz liczbę zamiast ścieżki, podkreśla błąd.

Plik `.d.ts` nie zawiera działającego kodu, tylko opis. Porównaj:

```ts
// zwykły plik .ts: opis i działanie
export function dodaj( a: number, b: number ): number {
	return a + b;
}

// plik .d.ts: sam opis
export declare function dodaj( a: number, b: number ): number;
```

## Co jest w folderze

| Plik | Co opisuje | Wersja |
| --- | --- | --- |
| `deno.d.ts` | wszystkie funkcje `Deno.…` | |
| `ende.d.ts` | to samo dla Ende | 2026.12.12 |
| `preact.d.ts` | Preact, hooki, JSX i `preact-render-to-string` | 11.3.0 |
| `preact-signals.d.ts` | sygnały | 2.12.0 |
| `remap.d.ts` | te same typy pod nazwami `@cis/tsx-web/remap/…` | |
| `LICENSE-MIT.txt` | licencja tych definicji | |

## `deno.d.ts` albo `ende.d.ts`

W projekcie może być tylko **jeden** z nich. Oba opisują te same nazwy, więc razem dałyby błędy o podwójnych definicjach. `init` wybiera sam: uruchomiony w Deno kopiuje `deno.d.ts`, a w Ende `ende.d.ts`.

## Jak je dodać

- w nowym projekcie: odpowiedz „tak” na ostatnie pytanie `init`
- w istniejącym: uruchom `init` jeszcze raz; dopisze tylko to, czego brakuje

Razem z nimi powstaje `tsconfig.json`, który mówi edytorowi, gdzie ich szukać.

## Kto ich używa

- **Edytor**: tak, do podpowiedzi.
- **Serwer**: nie. Strona działa tak samo bez tego folderu.
- **Przeglądarka**: nie. Nigdy tam nie trafiają.

Folder można więc w każdej chwili usunąć i nic się nie zepsuje.

## Skąd pochodzą

To definicje autorów Deno, Ende i Preacta, z opisami przetłumaczonymi na polski. Wszystkie są na licencji MIT.

## Czytaj dalej

- [Czym jest TypeScript](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TypeScript)
- [Pliki `.d.ts`: podręcznik TypeScriptu](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html)
- [Dokumentacja funkcji Deno](https://docs.deno.com/api/deno/)
- [Dokumentacja funkcji Ende](https://docs.ende.sh/api/ende/)
