# icode/bench

Zestaw testów porównawczych serializacji MoonBit, porównujący wydajność i rozmiar `icode`, `moonbitlang/protobuf` oraz standardowej biblioteki `@json` na tym samym zbiorze danych.

## Zbiór danych testowych

- `log`: 10 000 ustrukturyzowanych logów dostępu
- `mesh`: 25 000 wierzchołków siatki trójkątów 3D
- `minecraft_savedata`: 500 głęboko zagnieżdżonych zapisów stanów graczy
- `mk48`: 1 000 klatek aktualizacji encji i terenu w czasie rzeczywistym

## Uruchomienie testów

Uruchom testy porównawcze w trybie release zarówno w środowisku Native, jak i Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Uruchom wszystkie testy walidacyjne cyklu kodowania i dekodowania oraz testy dymne `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analiza wydajności i generowanie wykresów

Zbierz próbki gorących punktów za pomocą Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksportuj tekstowy kod pośredni Wasm-GC (WAT) w celu analizy inlinowania i sprawdzania granic:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Podglądaj lokalnie lub prześlij wykresy SVG porównujące trzy biblioteki, a następnie zaktualizuj dokumentację testów:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
