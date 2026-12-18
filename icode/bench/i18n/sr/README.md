# icode/bench

MoonBit paket za referentna testiranja serializacije, koji na istom skupu podataka upoređuje performanse i veličinu `icode`, `moonbitlang/protobuf` i standardne biblioteke `@json`.

## Skup podataka za testiranje

- `log`: 10.000 strukturiranih zapisa dnevnika pristupa
- `mesh`: 25.000 3D trokutnih mreža temena
- `minecraft_savedata`: 500 duboko ugnježđenih sačuvanih stanja igrača
- `mk48`: 1.000 kadrova ažuriranja entiteta i terena u realnom vremenu

## Pokretanje procene

Izvršite release referentna testiranja pod Native i Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Izvršite sve dvosmerne provere kodiranja i dekodiranja i `@bench` dimne testove:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Profiling performansi i generisanje grafikona

Prikupite uzorke vrućih tačaka Native Time Profiler-a (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Izvezite tekstualni međukod Wasm-GC (WAT) za analizu inlinisanja i provera granica:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Lokalno pregledajte ili učitajte SVG grafikone poređenja tri biblioteke i ažurirajte dokument procene:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
