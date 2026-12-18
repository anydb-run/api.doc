# icode/bench

Seriaĵa benchmark-testaro por MoonBit, kiu sub la sama datumaro komparas la rendimenton kaj volumenon de `icode`, `moonbitlang/protobuf` kaj la norma biblioteko `@json`.

## Testa datumaro

- `log`: 10 000 strukturitaj aliro-ĵurnaloj
- `mesh`: 25 000 verticoj de 3D-triangula reto
- `minecraft_savedata`: 500 profunde nestitaj ludanto-arkivoj
- `mk48`: 1 000 realtempaj entoj kaj tereno-ĝisdatigaj kadroj

## Plenumo de la taksado

Plenumu la liberigan benchmarkon aparte sub Native kaj Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Plenumu ĉiujn kodo-dokodo retirkontrolojn kaj la `@bench`-fum-teston:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Rendimentanalizo kaj grafikaĵgenerado

Kolektu varmepunktajn specimenojn per la Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksportu la tekstan interkodon de Wasm-GC (WAT) por analizi enliniigojn kaj limkontrolojn:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Antaŭrigardu loke aŭ alŝutu la SVG-grafikaĵon komparantan la tri bibliotekojn, kaj ĝisdatigu la taksadan dokumenton:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
