# icode/bench

MoonBit سېرىياللاش ئاساسلىق سىناق توپلىمى؛ ئوخشاش بىر پارتا سانلىق مەلۇمات توپلىمىدا `icode`، `moonbitlang/protobuf` بىلەن ئۆلچەملىك كىتابخانا `@json` نىڭ ئىقتىدارى ۋە ھەجىمىنى سېلىشتۇرىدۇ.

## سىناق سانلىق مەلۇمات توپلىمى

- `log`：10 مىڭ خاتىرىلىك قۇرۇلمىلىق زىيارەت خاتىرىسى
- `mesh`：25 مىڭ دانە 3D ئۈچبۇلۇڭلۇق چوققا تورى
- `minecraft_savedata`：500 دانە چوڭقۇر قەۋەتلەنگەن ئوينىغۇچى ساقلاش ھۆججىتى
- `mk48`：1 مىڭ دانە ھەقىقىي ۋاقىتلىق ئەترەت ۋە يەر شەكلى يېڭىلاش رامكىسى

## باھالاشنى ئىجرا قىلىش

Native ۋە Wasm-GC تە ئايرىم-ئايرىم ھالدا release ئاساسلىق سىنىقىنى ئىجرا قىلىڭ：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

بارلىق كودلاش-ئېچىش قارمۇقارشى تەكشۈرۈشلىرى ۋە `@bench` دىملىق سىناقلىرىنى ئىجرا قىلىڭ：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## ئىقتىدار تەھلىلى ۋە دىياگرامما ھاسىل قىلىش

Native Time Profiler نىڭ قىزىق نۇقتا ئەۋرىشكىلىرىنى توپلاڭ (macOS `xctrace`)：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC نىڭ تېكىستلىك ئوتتۇرا كودىنى (WAT) چىقىرىپ ئىچكىگە قوشۇش ۋە چېگرا تەكشۈرۈشنى تەھلىل قىلىڭ：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

يەرلىك ئالدىن كۆرۈش ياكى ئۈچ كىتابخانا سېلىشتۇرۇش SVG دىياگراممىسىنى يوللاپ باھالاش ھۆججىتىنى يېڭىلاڭ：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
