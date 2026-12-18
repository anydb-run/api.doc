# icode-gen

Narzędzie wiersza poleceń do statycznej generacji kodu dla `anydb/icode`, oparte na oficjalnym parserze składni `moonbitlang/parser`, analizuje zewnętrzne atrybuty `#icode.*` i generuje kod kodowania/dekodowania bez refleksji.

## Instalacja

```bash
moon install anydb/icode/icode-gen
```

Domyślnie instalowane w `~/.moon/bin/icode-gen`.

## Użycie w wierszu poleceń

Uruchom w głównym katalogu projektu lub w określonym katalogu:

```bash
# Przeskanuj bieżący katalog i wygeneruj lub zaktualizuj pliki *.icode.mbt
icode-gen

# Przeskanuj tylko określony pakiet lub plik
icode-gen src/model.mbt lib/

# Sprawdź, czy wygenerowane pliki są aktualne (odpowiednie dla CI; jeśli pliki są nieaktualne, zwróć kod wyjścia różny od zera)
icode-gen --check
```

## Konfiguracja i adnotacje

W katalogu pakietu używającym `#icode.*` należy skonfigurować `moon.pkg` (dwuczęściowe atrybuty narzędzi zewnętrznych naturalnie nie generują ostrzeżeń, nie trzeba tłumic żadnych ostrzeżeń kompilatora):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` automatycznie odczytuje `@alias` z pliku `moon.pkg` w katalogu pakietu (domyślnie `@icode`; jeśli bezpośrednio zaimportowano `"anydb/icode/lib"` bez aliasu, używany jest `@lib`).

Obsługiwane adnotacje typów i pól:

- `#icode._`: generuje zarówno koder, jak i dekoder
- `#icode.encode` / `#icode.decode`: generuje wyłącznie logikę kodowania lub dekodowania (można stosować pojedynczo lub łącznie)
- `#icode.default` (stosowane przy strukturze lub polu końcowym): umożliwia wypełnienie brakujących pól końcowych za pomocą `Default::default()` podczas dekodowania starszych danych
- `#icode.default(expr)` (stosowane przy polu): brakujące pole jest inicjalizowane niestandardowym wyrażeniem domyślnym
- `#icode.skip`: pomija serializację i deserializację danego pola

## Zasady skanowania katalogów

`icode-gen` przetwarza tylko zwykłe pliki źródłowe `.mbt`, pomijając `*.icode.mbt`, `*_test.mbt` i `*_wbtest.mbt`. Podczas skanowania automatycznie pomija następujące katalogi budowania, zależności i ukryte, a także nie podąża za linkami symbolicznymi, aby uniknąć błędów związanych z zawieszonymi linkami:

- Wszystkie katalogi zaczynające się od `.` (np. `.git`, `.mooncakes`, `.repos`, `.agents`)
- Katalogi `_build`, `target`, `node_modules`, `doc`, `_tmpl` oraz katalogi symboli debugowania `*.dSYM`
