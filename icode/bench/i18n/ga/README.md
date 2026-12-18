# icode/bench

Suite tacaíochta sraithrithe MoonBit a dhéanann comparáid idir `icode`, `moonbitlang/protobuf` agus an leabharlann chaighdeánach `@json` maidir le feidhmíocht agus méid ar an sraith sonra céanna.

## Sraitheanna sonra tástála

- `log`: 10,000 urluar log rochtana struchtúrtha
- `mesh`: greill trionsóil 3D le 25,000 bhoinn
- `minecraft_savedata`: 500 comhad sábháilte cluicheora leabaithe go domhain
- `mk48`: 1,000 frámh nuashonraithe eanalltaí agus tírdhreach i bhfíoram

## Rith na tacaíochtaí

Rith tacaíochtaí release faoi Native agus Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Rith gach seiceáil fithise dhá-threo (códáil/díchódáil) agus tástáil tite `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Proifíliú feidhmíochta agus giniúna grafanna

Bailigh samplaí spotaí tite ó Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Iolaraigh cód eatarthréimhsí teacsa Wasm-GC (WAT) chun ionstróic agus seiceáil teorainneacha a anailísiú:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Réamhamharc go áitiúil nó uasluchtaigh grafanna SVG comparáide trí leabharlainne agus nuasholáir an doiciméad tacaíochta:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
