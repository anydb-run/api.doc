# icode/bench

MoonBit-samanburðarmælingapakki fyrir seríulögun, sem bætir saman `icode`, `moonbitlang/protobuf` og staðlaða forritunarsafnið `@json` hvað varðar afkastagetu og stærð á sömu gagnasöfnunum.

## Gagnasöfn fyrir prófanir

- `log`: 10.000 skipulögðar aðgangsskrár
- `mesh`: 25.000 hornpunktar í 3D þríhyrningsneti
- `minecraft_savedata`: 500 djúpt fléttaðar leikmannavistunarskrár
- `mk48`: 1.000 rauntímarammar með uppfærslum á verum og landslagi

## Keyrsla matsins

Keyrslu release-samanburðarmælingarnar á Native og Wasm-GC hvorri fyrir sig:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Keyrslu allri fram- og tilbækóðunarprófunir ásamt `@bench`-brunaprófunum:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Afkastagreining og grafgerð

Safnaðu vinsælustu sýnum frá Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Fluttu út textamiðkóða Wasm-GC (WAT) til að greina innfelldan kóða og jaðarathuganir:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Forskoðaðu eða sendu inn samanburðargraf á SVG-formi þriggja forritunarsafna og uppfærðu matsskjal:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
