# icode/bench

MoonBit сериализация эталондық тест жиынтығы, деректердің бір топтамасында `icode`, `moonbitlang/protobuf` және стандартты кітапханадағы `@json` өнімділігі мен көлемін салыстырады.

## Тест деректері

- `log`: 10 мың құрылымдалған кіру журналы
- `mesh`: 25 мың 3D үшбұрыштың төбелерінен тұратын тор
- `minecraft_savedata`: терең ішкі қабатталған 500 ойыншы сақталған деректері
- `mk48`: 1 мың нақты уақыттағы нысаналар мен жер бедері жаңарту кадрлары

## Бағалауды жүргізу

Native және Wasm-GC орталарында release эталондық тесттерін бөлек-бөлек жүргізу:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Барлық кодтау-декодтау қайтарымды тексерулерін және `@bench` дымқыл сынақтарын жүргізу:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Өнімділікті талдау және диаграммалар жасау

Native Time Profiler арқылы ысты нүктелер үлгісін жинау (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC мәтіндік аралық кодын (WAT) экспорттап, ішке енгізу мен шекара тексерулерін талдау:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Үш кітапхананы салыстыратын SVG диаграммасын жергілікті түрде алдын ала қарау немесе жүктеп, бағалау құжатын жаңарту:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
