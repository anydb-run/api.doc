# ihash/bench

Zestaw benchmarków szybkich, niekryptograficznych funkcji skrótu i generowania strumieni kluczy, porównujący przepustowość [ihash](https://github.com/anydb-run/api/tree/main/ihash), `Hasher` ze standardowej biblioteki MoonBit oraz referencyjnej implementacji w języku Rust.

## Sposób uruchamiania

Uruchom benchmarki w konfiguracji release dla środowiska Native lub Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Uruchom grupę kontrolną w języku Rust oraz kompleksowy benchmark MoonBit dla różnych platform docelowych:

```bash
bun ./ihash/bench/script/run.js
```

Wyświetl podgląd lub wygeneruj porównawcze wykresy SVG oraz uruchom profilowanie wydajności:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Testowane elementy

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: porównanie przepustowości obliczania skrótów przez `@ihash.hash64` i `Hasher` ze standardowej biblioteki dla różnych długości danych wejściowych w bajtach
- `stream_1m`: przepustowość `@ihash.Stream::fill` podczas ciągłego generowania 1 MiB pseudolosowego strumienia kluczy
