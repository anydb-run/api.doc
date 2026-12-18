# icode/bench

Комплект за сравнителни тестове на сериализацията в MoonBit, който сравнява производителността и размера на `icode`, `moonbitlang/protobuf` и стандартната библиотека `@json` върху един и същ набор от данни.

## Тестови набор от данни

- `log`: 10 хиляди структурирани записвания от дневника на достъпа
- `mesh`: 25 хиляди върха на 3D триъгълникова мрежа
- `minecraft_savedata`: 500 дълбоко вложени запазени състояния на играчи
- `mk48`: 1 хиляда кадъра с актуализации на сущности и терен в реално време

## Стартиране на оценяването

Стартирайте release теста за производителност съответно в Native и Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Стартирайте всички проверки на цикъла кодиране/декодиране и дим-тестовете на `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Анализ на производителността и генериране на диаграми

Съберете горещи извадки от Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Експортирайте текстовия междинен код (WAT) на Wasm-GC за анализ на инлайн и проверките на границите:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Прегледайте локално или качете SVG диаграмата за сравнение на трите библиотеки и актуализирайте документацията на оценяването:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
