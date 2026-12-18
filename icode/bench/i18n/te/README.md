# icode/bench

MoonBit సీరియలైజేషన్ బెంచ్‌మార్క్ టెస్ట్ సూట్, ఒకే డేటాసెట్ బ్యాచ్‌పై `icode`, `moonbitlang/protobuf` మరియు ప్రామాణిక లైబ్రరీ `@json` యొక్క పనితీరు మరియు పరిమాణాలను పోల్చుతుంది。

## టెస్ట్ డేటాసెట్

- `log`: 10,000 నిర్మాణాత్మక యాక్సెస్ లాగ్‌లు
- `mesh`: 25,000 3D త్రికోణ శీర్షాల గ్రిడ్
- `minecraft_savedata`: 500 లోతైన నెస్టెడ్ ప్లేయర్ సేవ్‌లు
- `mk48`: 1,000 రియల్‌టైమ్ ఎంటిటీ మరియు టెర్రెయిన్ అప్డేట్ ఫ్రేమ్‌లు

## మూల్యాంకనం నెలకొల్పడం

Native మరియు Wasm-GC పరిస్థితుల్లో విడుదల బెంచ్‌మార్క్‌లను విడివిడిగా నెలకొలపండి：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

అన్ని ఎన్‌కోడ్-డీకోడ్ రౌండ్‌ట్రిప్ ధృవీకరణలు మరియు `@bench` స్మోక్ టెస్ట్‌లను నెలకొలపండి：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## పనితీరు విశ్లేషణ మరియు ఛార్ట్ సృష్టి

Native Time Profiler హాట్‌స్పాట్ నమూనాలను సేకరించండి (macOS `xctrace`)：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC టెక్స్ట్ ఇంటర్మీడియట్ కోడ్ (WAT)ను ఎగుమతి చేసి ఇన్‌లీనింగ్ మరియు బౌండరీ చెక్‌లను విశ్లేషించండి：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

స్థానికంగా ప్రివ్యూ చేయండి లేదా మూడు లైబ్రరీల పోలిక SVG ఛార్ట్‌ను అప్‌లోడ్ చేసి మూల్యాంకన పత్రాన్ని నవీకరించండి：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
