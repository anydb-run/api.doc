# icode/bench

MoonBitov komplet za usporedne testove serializacije, koji na istom skupu podataka uspoređuje performanse i veličinu `icode`, `moonbitlang/protobuf` te standardne biblioteke `@json`.

## Skup podataka za testiranje

- `log`: 10 tisuća strukturiranih zapisa dnevnika pristupa
- `mesh`: mreža od 25 tisuća vrhova 3D trokuta
- `minecraft_savedata`: 500 duboko ugniježđenih pohranjenih stanja igrača
- `mk48`: 1 tisuća okvira ažuriranja entiteta i terena u stvarnom vremenu

## Izvođenje procjene

Pokrenite release benchmarke odvojeno u okruženjima Native i Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Pokrenite sve provjere ciklusa kodiranja/dekodiranja te dim-testove `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Analiza performansi i izrada grafikona

Prikupite uzorke najopterećenijih dijelova Native Time Profilerom (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Izvezite tekstualni međukod Wasm-GC (WAT) radi analize inline inženja i provjera granica:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Lokalno pregledajte ili postavite SVG grafikone za usporedbu triju biblioteka te ažurirajte dokumentaciju s rezultatima procjene:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
