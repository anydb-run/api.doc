# icode/bench

Testovacia súprava pre benchmarking serializácie MoonBit, ktorá na rovnakom súbore dát porovnáva výkon a veľkosť `icode`, `moonbitlang/protobuf` a štandardnej knižnice `@json`.

## Testovacie dáta

- `log`: 10 000 štruktúrovaných prístupových záznamov
- `mesh`: 25 000 trojuholníkových 3D vrcholových mriežok
- `minecraft_savedata`: 500 hlboko vnorených záloh hráčov
- `mk48`: 1 000 snímok aktualizácií entít a terénu v reálnom čase

## Spustenie hodnotenia

Spustite release benchmarky oddelene v prostrediach Native aj Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Spustite všetky reverzné overenia kódovania a dekódovania a dymové testy `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analýza výkonu a generovanie grafov

Zhromaždite vzorky najviac zaťažených miest s Native Time Profilerom (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exportujte textový intermediárny kód Wasm-GC (WAT) na analýzu vnorenia a overovania hraníc:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Miestne zobrazte alebo nahrajte SVG graf porovnávajúci tri knižnice a aktualizujte dokumentáciu hodnotenia:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
