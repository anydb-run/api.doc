# ihash/bench

Benchmarková sada pro vysokorychlostní nešifrovací hashování a generování klíčových proudů; porovnání propustnosti [ihash](https://github.com/anydb-run/api/tree/main/ihash) se standardní knihovnou `Hasher` v MoonBitu a referenční implementací v Rustu.

## Způsob spuštění

Spusťte produkční benchmark v režimu Native nebo Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Spusťte srovací testy Rustu a komplexní hodnocení MoonBitu napříč cíli:

```bash
bun ./ihash/bench/script/run.js
```

Náhled nebo generování srovnávacích SVG grafů a spuštění profilování výkonu:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Hodnocené položky

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: porovnání propustnosti výpočtu souhrnu mezi `@ihash.hash64` a standardní knihovnou `Hasher` při různých délkách vstupních bajtů
- `stream_1m`: propustnost metody `@ihash.Stream::fill` při souvislém generování 1 MiB pseudonáhodného klíčového proudu
