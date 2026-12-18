# icode/bench

Sada benchmarků serializace MoonBit porovnává výkon a velikost `icode`, `moonbitlang/protobuf` a standardní knihovny `@json` na stejné sadě dat.

## Testovací datová sada

- `log`: 10 000 strukturovaných záznamů přístupového protokolu
- `mesh`: 25 000 trojúhelníkových vrcholů 3D sítě
- `minecraft_savedata`: 500 hluboce vnořených hráčských uložených her
- `mk48`: 1 000 snímků aktualizací entit a terénu v reálném čase

## Spuštění hodnocení

Spusťte release benchmarky v prostředí Native i Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Spusťte všechny zpětné kontroly kódování a dekódování i dýmové testy `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Profiling výkonu a generování grafů

Sbírejte vzorky horkých bodů z Native Time Profileru (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exportujte textový mezikód Wasm-GC (WAT) pro analýzu inlinace a kontrol hranic:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Místně zobrazte nebo nahrajte SVG graf porovnávající tři knihovny a aktualizujte dokumentaci hodnocení:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
