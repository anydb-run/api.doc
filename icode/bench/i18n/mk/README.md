# icode/bench

Пакет за реперни тестирања на серијализацијата во MoonBit, кој ги споредува перформансите и обемот на `icode`, `moonbitlang/protobuf` и стандардната библиотека `@json` врз ист набор податоци.

## Набор податоци за тестирање

- `log`: 10 илјади структурирани дневници за пристап
- `mesh`: мрежа од 25 илјади темиња на 3D триаголници
- `minecraft_savedata`: 500 длабоко вгнездени зачувања на играчи
- `mk48`: 1 илјада фрејмови за ажурирања на ентитети и терен во реално време

## Извршување на оценувањето

Извршете ги реперните тестирања во режим release и во Native и во Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Извршете ги сите проверки на двонасочното кодирање/декодирање и дим-тестовите на `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Профилирање на перформансите и генерирање графикони

Соберете примероци од жешките точки со Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Извезете го текстуалниот посреден код (WAT) за Wasm-GC за да ги анализирате инлајнирањето и проверките на границите:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Прегледајте локално или прикачете ги SVG-графиконите за споредба на трите библиотеки и ажурирајте ја документацијата за оценувањето:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
