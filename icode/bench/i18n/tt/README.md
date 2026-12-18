# icode/bench

MoonBit сериаллаштыру базис сынау җыелмасы бер үк мәгълүматлар җыелмасында `icode`, `moonbitlang/protobuf` һәм стандарт китапханә `@json` җитештерүчәнлеген һәм күләмен чагыштыра.

## Сынау мәгълүматлары җыелмасы

- `log`: 10 мең структурирланган керү журналы язмасы
- `mesh`: 25 мең 3D өчпочмак түбәләреннән торган челтәр
- `minecraft_savedata`: 500 тирән эч эчкә ясалган уенчы сакланмасы
- `mk48`: 1 мең реаль вакыттагы объектлар һәм җир рельефы яңарту кадрлары

## Бәяләүне үткәрү

release базис сынауларын Native һәм Wasm-GC шартларында аерым үткәрү:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

барлык кодлау-кодтан ачу туры-кайтау тикшерүләрен һәм `@bench` дымлы сынауларын үткәрү:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Җитештерүчәнлекне анализлау һәм графиклар төзү

Native Time Profiler ярдәмендә иң актив өлешләргә кагылышлы үрнәкләр җыю (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC текст урта кодын (WAT) экспортлап, инлайнын һәм чикләрне тикшерүне анализлау:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

өч китапханәне чагыштыручы SVG-графикларны җирле рәвештә карау яки йөкләү һәм бәяләү документларын яңарту:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
