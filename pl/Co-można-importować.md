**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-you-can-import)

Z paczki `@cis/tsx-web` importujesz gotowe części. Każda ma własny adres, więc strona dostaje tylko to, czego używa.

| Adres | Co daje | Strona |
| --- | --- | --- |
| `@cis/tsx-web` | `start` | [Plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy) |
| `@cis/tsx-web/routes/guidebar` | `RoutesGuide` | [Nawigacja (RoutesGuide)](https://github.com/mod-by-cis/tsx-web/wiki/Nawigacja-RoutesGuide) |
| `@cis/tsx-web/page/hydration` | `hydrate` | [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration) |
| `@cis/tsx-web/page/error-boundary` | `ErrorBoundary` | [Ożywianie (hydration)](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration#osłona-errorboundary) |
| `@cis/tsx-web/routes/bindtitle` | `Title` | [Nagłówki (Title)](https://github.com/mod-by-cis/tsx-web/wiki/Nagłówki-Title) |
| `@cis/tsx-web/elements/title` | `TitleSection`, `TitleArticle` | [Nagłówki (Title)](https://github.com/mod-by-cis/tsx-web/wiki/Nagłówki-Title) |
| `@cis/tsx-web/elements/table` | `Table`, `Box`, `Row`, `Col`, `repeat` | [Tabela (Table)](https://github.com/mod-by-cis/tsx-web/wiki/Tabela-Table) |
| `@cis/tsx-web/pipes/tec` | `tec`, `tecs`, `Tec` | [Kod (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) |
| `@cis/tsx-web/pipes/tex` | `tex`, `texBlock`, `Tex` | [Wzory (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex) |

Początek adresu mówi, czym jest dana część:

- `routes`: adresy i nawigacja
- `page`: ożywianie, czyli części strony, które reagują na użytkownika
- `pipes`: rury, czyli szablony z tagiem (`` tec`…` ``, `` tec( "ts" )`…` ``) dla kodu i wzorów; są w każdym projekcie. Zobacz [Czym jest rura](https://github.com/mod-by-cis/tsx-web/wiki/Pliki-projektu#czym-jest-rura-pipe)
- `elements`: nowe znaczniki HTML, opcjonalne

## `@cis/tsx-web` czy `jsr:@cis/tsx-web`

To ta sama paczka.

- `jsr:@cis/tsx-web` to **pełny adres**. Działa wszędzie, także w terminalu.
- `@cis/tsx-web` to **skrót**. Działa w projekcie, bo `deno.json` mówi, co znaczy:

```json
"imports": {
	"@cis/tsx-web": "jsr:@cis/tsx-web@^0.1.0-rc.1"
}
```

W plikach strony używaj skrótu. Wersję zmieniasz wtedy w jednym miejscu. Szerzej: [Skąd importować](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować).

## Co wolno w ożywianych komponentach

Kod ożywianego komponentu działa w przeglądarce, więc nie każdy import ma tam sens.

| Adres | Strona | Ożywiany komponent |
| --- | --- | --- |
| `/page/hydration`, `/page/error-boundary` | tak | tak |
| `/routes/bindtitle`, `/elements/title`, `/elements/table`, `/pipes/tec` | tak | tak |
| `/pipes/tex` | tak | nie: wzory powstają na serwerze |
| `/routes/guidebar` | tak | nie: nawigacja powstaje na serwerze |

## Style

Części mają własny CSS. Trafia on tylko na strony, które ich używają. Nie trzeba go nigdzie dołączać.

## Przykład strony

```tsx
import { RoutesGuide } from "@cis/tsx-web/routes/guidebar";
import { tec } from "@cis/tsx-web/pipes/tec";
import { Title } from "@cis/tsx-web/routes/bindtitle";

export const title = "O kotach";
export const guide = RoutesGuide( { pos: "B", name: "Koty" } );

export default function OKotach() {
	return (
		<main class="page">
			<Title level="h1">O kotach</Title>
			<p>Kot w kodzie: {tec`const kot = "Mruczek";`}</p>
		</main>
	);
}
```
