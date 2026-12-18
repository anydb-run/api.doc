# ihash/bench

Benchmarkový balík pre vysokorýchlostné nešifrovacie hašovanie a generovanie kľúčových tokov, porovnávajúci priepustnosť [ihash](https://github.com/anydb-run/api/tree/main/ihash) so štandardnou knižnicou `Hasher` v MoonBit a referenčnou implementáciou v Ruste.

## Spôb spustenia

Spustite release benchmark v prostredí Native alebo Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Spustite kontrolnú skupinu v Ruste a komplexné testovanie MoonBit naprieč cieľmi:

```bash
bun ./ihash/bench/script/run.js
```

Zobrazte náhľad alebo vygenerujte porovnávací SVG graf a spustite profilovanie výkonu:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Položky testovania

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Porovnanie priepustnosti hašovania pre `@ihash.hash64` a štandardnú knižnicu `Hasher` pri rôznych dĺžkach vstupných bajtov
- `stream_1m`: Priepustnosť pri súvislom generovaní 1 MiB pseudonáhodného kľúčového toku pomocou `@ihash.Stream::fill`
