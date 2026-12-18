# icode/bench

MoonBit-en serializazio-erreferentzia-probak, datu-multzo berarekin `icode`, `moonbitlang/protobuf` eta liburutegi estandarrerako `@json`-en errendimendua eta tamaina alderatzen ditu.

## Proba-datu-multzoak

- `log`：10.000 egitura-dun sarbide-log
- `mesh`：25.000 3D triangeluren erpin-sarea
- `minecraft_savedata`：500 sakon nestatutako jokalariaren biltegiratze-fitxategi
- `mk48`：1.000 denbora errealeko entitate- eta lurralde-eguneratze-marka

## Ebaluazioa exekutatzea

Exekutatu argitalpenaren erreferentzia-probak Native eta Wasm-GC inguruneetan, bakoitzean：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Exekutatu kodetu-deskodetuko joan-etorriko egiaztapen guztiak eta `@bench`-en ke-probak：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Errendimenduaren analisia eta grafikoak sortzea

Bildu Native Time Profiler-eko lagin beroak (macOS-eko `xctrace`)：

```bash
moon run --release --target native --profile icode/bench
```

Esportatu Wasm-GC-ko testu-bitarteko kodea (WAT) inline- eta muga-egiaztapenak aztertzeko：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Aurrebistatu tokian edo igo hiru liburutegien alderaketa-SVG grafikoak, eta eguneratu ebaluazioaren dokumentazioa：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
