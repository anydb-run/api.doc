# anydb/icode

Biblioteka kolumnowej serializacji i deserializacji danych binarnych w MoonBit, przeznaczona dla dwóch celów: Native (LLVM) oraz Wasm-GC. Zachowuje pełną interoperacyjność bajt po bajcie z wersją `icode` w Rust oraz `@i18n.site/icode` w JS na podstawie protokołu little-endian.

Pola tego samego typu są reorganizowane w kolumny; w połączeniu z kompresją bitową, korekcją wyjątków PFOR, segmentowanym słownikiem ciągów znaków oraz kanałami v128 SIMD i skalarne, rozwiązanie zapewnia zarówno wysoką przepustowość, jak i mały rozmiar danych zakodowanych.

## Instalacja i konfiguracja

Dodaj do projektu zależności czasu wykonania oraz zainstaluj narzędzie wiersza poleceń do generowania kodu:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

W katalogu pakietu wymagającym kodowania i dekodowania skonfiguruj `moon.pkg` (używając przestrzeni nazw atrybutów narzędzi zewnętrznych MoonBit `#icode.*`; kompilator zgłasza zero ostrzeżeń, nie ma potrzeby wyłączania żadnych alertów):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Szybki start

Oznacz strukturę lub wyliczenie atrybutem `#icode._` (lub oddzielnie `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Uruchom `icode-gen`, aby wygenerować kod kodujący i dekodujący w plikach `*.icode.mbt` w tym samym katalogu (w trybie weryfikacji CI użyj `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

W kodzie biznesowym bezpośrednio serializuj lub deserializuj:

```moonbit
// Bezpośrednie kodowanie i dekodowanie
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Ponowne wykorzystanie bufora wyjściowego w celu zmniejszenia alokacji pamięci
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Własny limit długości dekodowania (ochrona przed złośliwymi, nieprawidłowymi danymi wejściowymi)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Struktura modułów

- `anydb/icode/lib`: podstawowy silnik binarny czasu wykonania dla formatu kolumnowego (`Encode`, `Decode`, `Out`, `IcodeError`, dekodery kompresji SIMD i skalarne)
- `anydb/icode/ast`: biblioteka do parsowania składni i generowania kodu `#icode.*` oparta na `moonbitlang/parser`
- `anydb/icode/icode-gen`: samodzielne narzędzie wykonywalne `icode-gen` do generowania kodu, skanujące kod źródłowy i tworzące pliki `*.icode.mbt`

## Ocena wydajności

Na podstawie czterech zestawów testów porównawczych — `log`, `mesh`, `minecraft_savedata` i `mk48` — porównanie oficjalnych `moonbitlang/protobuf` oraz `@json` w środowiskach Native (Apple M2 Max) i Wasm-GC (moonrun release):

- W porównaniu z `moonbitlang/protobuf`: geometryczna średnia przepustowość serializacji dla obu celów wzrosła 16,5-krotnie (Native 31,0-krotnie, Wasm-GC 8,8-krotnie), deserializacja wzrosła 10,8-krotnie (Native 8,9-krotnie, Wasm-GC 13,0-krotnie), rozmiar surowych danych zmniejszył się o 57,5%
- W porównaniu z `core/json`: geometryczna średnia przepustowość serializacji dla obu celów wzrosła 23,6-krotnie (Native 33,1-krotnie, Wasm-GC 16,8-krotnie), deserializacja wzrosła 28,8-krotnie (Native 26,7-krotnie, Wasm-GC 31,1-krotnie), rozmiar surowych danych zmniejszył się o 87,6%

![Porównanie przepustowości serializacji i deserializacji w MoonBit (Native i Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Porównanie rozmiaru danych zakodowanych w MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
