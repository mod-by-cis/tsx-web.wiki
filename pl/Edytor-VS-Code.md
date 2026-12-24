**Polski** · [English](https://github.com/mod-by-cis/tsx-web/wiki/VS-Code-editor)

🌐️TSX-WEB działa z każdym edytorem. Ta strona pokazuje, jak ustawić **VS Code**, żeby podpowiadał i znajdował błędy, zanim otworzysz stronę.

## Rozszerzenie TypeScript 7

<https://marketplace.visualstudio.com/items?itemName=TypeScriptTeam.native-preview>

Wydaje je Microsoft, jest darmowe. Zawiera **natywny TypeScript 7**, czyli zwykły program, a nie skrypt dla Node. Dla 🌐️TSX-WEB ma dwa zastosowania:

1. **Edytor.** Podpowiedzi, przechodzenie do definicji i lista błędów działają szybciej.
2. **Loader bez Node.** 🌐️TSX-WEB używa tego samego programu do zamiany TypeScriptu na JavaScript. Znajduje go sam, nie trzeba niczego ustawiać.

### Instalacja

`init` tworzy `.vscode/extensions.json` (chyba że podasz `--no-tip-vscode`). VS Code po otwarciu projektu zaproponuje wtedy polecane rozszerzenia: TypeScript 7, Deno i Even Better TOML. Można też kliknąć link wyżej.

Obok powstaje `.vscode/settings.json`: formatowanie przez `deno fmt` przy zapisie, schemat dla `ConfigTSXWEB.toml` i włączony TypeScript 7 w edytorze.

### Włączenie w edytorze

Otwórz paletę poleceń (`Ctrl+Shift+P`) i wybierz `TypeScript: Enable TypeScript 7`. To samo robi wpis w ustawieniach:

```json
"js/ts.experimental.useTsgo": true
```

To włączenie dotyczy tylko edytora. Loader działa także bez niego, wystarczy zainstalowane rozszerzenie.

### Gdzie leży program

```
%USERPROFILE%\.vscode\extensions\typescriptteam.native-preview-…\
  node_modules\@typescript\typescript-win32-x64\lib\tsc.exe
```

W ścieżce jest folder `node_modules`, ale to tylko nazwa. `tsc.exe` nie potrzebuje Node.

## Rozszerzenie Deno

<https://marketplace.visualstudio.com/items?itemName=denoland.vscode-deno>

Zna `deno.jsonc`, więc rozumie importy z `jsr:`, adresy `https://` i skróty, takie jak `@cis/tsx-web`. Sam TypeScript w edytorze `deno.jsonc` nie czyta i może podkreślać taki import na czerwono, choć strona działa poprawnie.

## `tsconfig.json` i `types/`

`init` dodaje je sam, chyba że podasz `--no-types`. Są tylko dla edytora:

- `tsconfig.json` mówi TypeScriptowi, jak czytać TSX
- `types/` zawiera [definicje typów](https://github.com/mod-by-cis/tsx-web/wiki/Definicje-typów) z opisami po polsku

Serwer z nich nie korzysta. Deno czyta tylko `deno.jsonc`.

## Czytaj dalej

- [Czym jest TypeScript](https://github.com/mod-by-cis/tsx-web/wiki/Czym-jest-TypeScript)
- [Ustawienia: loader](https://github.com/mod-by-cis/tsx-web/wiki/Ustawienia-ConfigTSXWEB#loader)
- [Rozszerzenie Deno: dokumentacja](https://docs.deno.com/runtime/reference/vscode/)
