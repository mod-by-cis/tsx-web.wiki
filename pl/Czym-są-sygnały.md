**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/What-are-signals)

**Sygnał** to wartość, która sama powiadamia stronę, że się zmieniła. Odświeża się tylko miejsce, które ją pokazuje, a nie cały komponent.

```tsx
import { signal } from "@preact/signals";

const licznik = signal( 0 );

function Licznik() {
	return <button type="button" onClick={() => licznik.value++}>{licznik}</button>;
}
```

- `signal( 0 )` tworzy sygnał z wartością początkową
- `.value` czyta albo zmienia wartość
- `{licznik}` w TSX pokazuje ją i sam pilnuje zmian

## Cztery funkcje na start

| Funkcja | Co robi | Przykład |
| --- | --- | --- |
| `signal` | wartość, którą można zmienić | `const ile = signal( 2 )` |
| `computed` | wartość wyliczona z innych | `const razem = computed( () => ile.value * 10 )` |
| `effect` | zrób coś po każdej zmianie | `effect( () => console.log( ile.value ) )` |
| `useSignal` | sygnał należący do jednego komponentu | `const ile = useSignal( 0 )` |

`computed` sam wie, od czego zależy. Gdy zmieni się `ile`, zmieni się i `razem`.

## Sygnał czy `useState`

| | `useState` | sygnał |
| --- | --- | --- |
| co się odświeża | cały komponent | tylko miejsce z wartością |
| wspólna wartość dla wielu komponentów | trzeba przekazywać | wystarczy import |

Do jednego przełącznika wystarczy `useState`. Sygnały pomagają, gdy wiele części strony patrzy na te same dane.

## Włączenie w 🌐️TSX-WEB

Sygnały są osobną biblioteką. `init` dodaje je sam, w dwóch plikach.

W `deno.jsonc`, w `imports`:

```json
"@preact/signals": "https://esm.sh/@preact/signals@2.12.0?external=preact,@preact/signals-core",
"@preact/signals/utils": "https://esm.sh/@preact/signals@2.12.0/utils?external=preact,@preact/signals-core,@preact/signals",
"@preact/signals-core": "https://esm.sh/@preact/signals-core@1.15.0"
```

W `ConfigTSXWEB.toml`:

```toml
browser-imports = [ "preact", "preact/", "@preact/signals", "@preact/signals/utils", "@preact/signals-core" ]
```

`@preact/signals/utils` to pomocnicze komponenty i hooki do sygnałów. `@preact/signals-core` to sam silnik sygnałów, bez Preacta.

Preact 11 wymaga sygnałów od wersji 2.11.4.

Używaj ich w [ożywianych komponentach](https://github.com/mod-by-cis/tsx-web/wiki/Ożywianie-Hydration). Na serwerze sygnał utworzony poza komponentem byłby wspólny dla wszystkich odwiedzających.

## Czytaj dalej

- [Przewodnik po sygnałach w Preact](https://preactjs.com/guide/v11/signals/)
- [Kod i opis](https://github.com/preactjs/signals)
- [Propozycja sygnałów w samym JavaScripcie](https://github.com/tc39/proposal-signals)
