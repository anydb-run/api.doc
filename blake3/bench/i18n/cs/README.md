# blake3/bench

BLAKE3 kryptografický hashovací benchmark a sada pro měření výkonu slučování podstromů, která měří propustnost napříci cíli a porovnává ji s oficiálními Rustovými knihovnami `blake3` a `b3_tree`.

Hlavní knihovna se nachází v [blake3](https://github.com/anydb-run/api/tree/main/blake3), univerzální benchmarkovací nástroj najdete v [bench](https://github.com/anydb-run/api/tree/main/bench).

## Spuštění

Spusťte release benchmark v prostředí Native nebo Wasm-GC (výstupem jsou metrika ve formátu JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Spusťte srovnávací testy v Rustu a komplexní testy napříci cíli v MoonBitu:

```bash
bun ./blake3/bench/script/run.js
```

Prohlédněte si lokálně nebo vygenerujte srovnávací diagramy ve formátu SVG a spusťte profilování hotspotů a analýzu WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Testované položky

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: propustnost jednorázového výpočtu hashe pomocí `@blake3.hash` při různých velikostech vstupu
- `hash_blocks_4m`: doba potřebná k výpočtu všech hashtů podbloků pomocí `@blake3.hash_blocks` pro velké bloky dat
- `merge_root`: doba potřebná k provedení Merkleova slučování pole hashtů podbloků pomocí `@blake3.merge_root`
