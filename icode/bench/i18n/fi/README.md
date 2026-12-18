# icode/bench

MoonBit serialisoinnin vertailutestisarja, jossa samalla tietojoukolla verrataan `icode`:n, `moonbitlang/protobuf`:n ja standardikirjaston `@json`:n suorituskykyä ja kokoa.

## Testitietojoukko

- `log`: 10 000 strukturoitua käyttöloogia
- `mesh`: 25 000 kolmiulotteista kolmion kärkipisteverkkoa
- `minecraft_savedata`: 500 syvästi lomittunutta pelaajan tallennustiedostoa
- `mk48`: 1 000 reaaliaikaista olennon ja maaston päivityskehystä

## Testiajot

Suorita release-vertailutestit erikseen Native- ja Wasm-GC-ympäristöissä:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Suorita kaikki koodaus–dekoodaus–pyörretarkistukset sekä `@bench`-savutestit:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Suorituskykyanalyysi ja kaavioiden luonti

Kerää Native Time Profilerin kuumakohtien näytteitä (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Vie Wasm-GC:n tekstimuotoinen välikoodi (WAT) sisäistysten ja rajatarkistusten analysointia varten:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Paikallinen esikatselu tai kolmen kirjaston vertailu-SVG-kaavion lataus sekä testidokumentoinnin päivitys:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
