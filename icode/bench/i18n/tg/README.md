# icode/bench

Маҷмӯи санҷишҳои меъёрии сериализатсияи MoonBit, ки дар як маҷмӯи додаҳо самаранокӣ ва ҳаҷми `icode`, `moonbitlang/protobuf` ва китобхонаи стандартӣ `@json`-ро муқоиса мекунад.

## Маҷмӯи додаҳои санҷишӣ

- `log`: 10 ҳазор сабти дастрасии сохторёфта
- `mesh`: 25 ҳазор қуллаи шабакаи сегонаҳои 3D
- `minecraft_savedata`: 500 захираи бозигар бо сохтори чуқур дохилшуда
- `mk48`: 1 ҳазор кадри навсозии воқеии объектҳо ва рельеф

## Гузаронидани арзёбӣ

Дар Native ва Wasm-GC санҷишҳои меъёрии release-ро алоҳида иҷро кунед:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Ҳамаи санҷишҳои дуҷонибаи рамзгузорӣ ва рамзкушоӣ ва санҷишҳои ҳокии `@bench`-ро иҷро кунед:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Таҳлили самаранокӣ ва тавлиди диаграммаҳо

Намунаҳои гармро аз Native Time Profiler ҷамъоварӣ кунед (дар macOS бо `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Коди миёнаи матнии Wasm-GC (WAT)-ро барои таҳлили инлайнинг ва санҷишҳои сарҳадӣ бароварда бароед:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Диаграммаи SVG-и муқоисавии се китобхонаро маҳаллан пешнамоиш кунед ё боргирӣ намуда, ҳуҷҷати арзёбиро навсозӣ кунед:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
