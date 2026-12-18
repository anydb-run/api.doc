# icode/bench

Набор эталонных тэстаў серыялізацыі MoonBit, які параўноўвае прадукцыйнасць і аб'ём `icode`, `moonbitlang/protobuf` і стандартнай бібліятэкі `@json` на адным і тым жа наборе даных.

## Тэставыя дадзеныя

- `log`: 10 тысяч структураваных запісаў журнала доступу
- `mesh`: сетка з 25 тысячамі вяршыняў 3D-трохвугольнікаў
- `minecraft_savedata`: 500 глыбока ўкладзеных файлаў захавання гульцоў
- `mk48`: 1 тысяча кадраў абнаўлення сутнасцей і рэльефу ў рэальным часе

## Правядзенне ацэнкі

Запусціце эталонныя тэсты ў рэжыме release асобна ў Native і ў Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Выканайце ўсе праверкі ўзаемнага кадавання і дэкадавання, а таксама дым-тэсты `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Аналіз прадукцыйнасці і генерацыя дыяграм

Збярыце выбаркі гарачых пунктаў Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Экспартуйце тэкставы прамежкавы код Wasm-GC (WAT) для аналізу ўнутраных выклікаў і праверак межаў:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Паглядзіце лакальна або загрузіце SVG-дыяграму параўнання трох бібліятэк і абнавіце дакументацыю ацэнкі:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
