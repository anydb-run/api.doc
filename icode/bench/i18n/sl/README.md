# icode/bench

MoonBitov komplet merilnih testov za serializacijo, ki na isti množici podatkov primerja zmogljivost in velikost knjižnice `icode`, knjižnice `moonbitlang/protobuf` ter standardne knjižnice `@json`.

## Množica testnih podatkov

- `log`: 10.000 strukturiranih dostopnih dnevniških vnosov
- `mesh`: 3D-mreža s 25.000 trikotničnih oglišč
- `minecraft_savedata`: 500 globoko gnezdenih shranjenih stanj igralcev
- `mk48`: 1.000 sličic posodobitev entitet in terena v realnem času

## Izvedba ocenjevanja

Izvedite merilne teste v načinu release tako v Native kot v Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Izvedite vse preverjanja dvostranskega kodiranja in dekodiranja ter preizkuse dimljenja `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analiza zmogljivosti in ustvarjanje grafikonov

Zberite vzorce najobremenjenejših mest s profilerjem Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Izvozite besedilni vmesni kod Wasm-GC (WAT) za analizo vstavkov in preverjanj meja:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Lokalno si ogledajte ali naložite SVG-grafikon s primerjavo treh knjižnic ter posodobite dokumentacijo ocenjevanja:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
