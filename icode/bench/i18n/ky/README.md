# icode/bench

MoonBit сериалдоо боюнча салыштырмалуу тест топтомунда, бирдей маалыматтар топтомунун негизинде `icode`, `moonbitlang/protobuf` жана стандарттык китепканадагы `@json` ыкмаларынын өндүрүмдүүлүгү менен көлөмү салыштырылат.

## Тесттик маалыматтар топтомдору

- `log`: 10 миң түзүмдүү кирүү журналы
- `mesh`: 25 миң 3D үч бурчтуктун чокуларын камтыган тор
- `minecraft_savedata`: терең ич ичине киргизилген 500 оюнчунун сакталган оюн маалыматы
- `mk48`: 1 миң реалдуу убакыттагы объект жана жер бетин жаңыртуу кадрлары

## Баалоону иштетүү

Native жана Wasm-GC чөйрөлөрүнүн ар биринде release режиминдеги салыштырмалуу тесттерди иштетүү:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Бардык коддоо-чечүү айланымынын текшерүүлөрүн жана `@bench` дымдоо тесттерин иштетүү:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Өндүрүмдүүлүктү талдоо жана диаграммаларды түзүү

Native Time Profiler аркылуу активдүү үлгүлөрдү чогултуу (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC тексттик орто кодуна (WAT) экспорттоп, ичине киргизүү жана чек аралык текшерүүлөрдү талдоо:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Үч китепкананы салыштырган SVG диаграммасын жергиликтүү алдын ала көрүү же жүктөө жана баалоо документин жаңыртуу:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
