**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-you-can-import)

Z paczki `@cis/tsx-web` importujesz gotowe części. Każda ma własny adres, więc strona dostaje tylko to, czego używa.

| Adres | Co daje | Strona |
| --- | --- | --- |
| `@cis/tsx-web` | `start` | [Plik startowy](https://github.com/mod-by-cis/tsx-web/wiki/Plik-startowy) |
| `@cis/tsx-web/guidebar` | `RoutesGuide` | [Nawigacja (RoutesGuide)](https://github.com/mod-by-cis/tsx-web/wiki/Nawigacja-RoutesGuide) |
| `@cis/tsx-web/island` | `island` | [Wyspy](https://github.com/mod-by-cis/tsx-web/wiki/Wyspy) |
| `@cis/tsx-web/title` | `Title`, `TitleSection`, `TitleArticle` | [Nagłówki (Title)](https://github.com/mod-by-cis/tsx-web/wiki/Nagłówki-Title) |
| `@cis/tsx-web/table` | `Table`, `Box`, `Row`, `Col`, `powtorz` | [Tabela (Table)](https://github.com/mod-by-cis/tsx-web/wiki/Tabela-Table) |
| `@cis/tsx-web/tec` | `tec`, `tecs`, `Tec` | [Kod (Tec)](https://github.com/mod-by-cis/tsx-web/wiki/Kod-Tec) |
| `@cis/tsx-web/tex` | `tex`, `texBlok`, `Tex` | [Wzory (Tex)](https://github.com/mod-by-cis/tsx-web/wiki/Wzory-Tex) |

## `@cis/tsx-web` czy `jsr:@cis/tsx-web`

To ta sama paczka.

- `jsr:@cis/tsx-web` to **pełny adres**. Działa wszędzie, także w terminalu.
- `@cis/tsx-web` to **skrót**. Działa w projekcie, bo `deno.json` mówi, co znaczy:

```json
"imports": {
	"@cis/tsx-web": "jsr:@cis/tsx-web@^0.1.0"
}
```

W plikach strony używaj skrótu. Wersję zmieniasz wtedy w jednym miejscu. Szerzej: [Skąd importować](https://github.com/mod-by-cis/tsx-web/wiki/Skąd-importować).

## Co wolno w wyspach

Kod wyspy działa w przeglądarce, więc nie każdy import ma tam sens.

| Adres | Strona | Wyspa |
| --- | --- | --- |
| `/island` | tak | tak |
| `/title`, `/table`, `/tec` | tak | tak |
| `/tex` | tak | nie: wzory powstają na serwerze |
| `/guidebar` | tak | nie: nawigacja powstaje na serwerze |

## Style

Części mają własny CSS. Trafia on tylko na strony, które ich używają. Nie trzeba go nigdzie dołączać.

## Przykład strony

```tsx
import { RoutesGuide } from "@cis/tsx-web/guidebar";
import { tec } from "@cis/tsx-web/tec";
import { Title } from "@cis/tsx-web/title";

export const tytul = "O kotach";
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
