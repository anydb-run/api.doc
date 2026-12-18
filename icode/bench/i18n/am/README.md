# icode/bench

የMoonBit ሴሪያላይዜሽን መደበኛ ሙከራ ስብስብ፤ በተመሳሳይ የውሂብ ስብስብ ስር የ`icode`፣ `moonbitlang/protobuf` እና የመደበኛ ላይብረሪ `@json` አፈጻጸም እና መጠን ይነጻጽራል።

## የሙከራ የውሂብ ስብስብ

- `log`፦ 10,000 የተደራጀ የመዳሰቢያ ሎግ
- `mesh`፦ 25,000 የ3D ሦስት ማዕዘን ጫፍ ኔትወርክ
- `minecraft_savedata`፦ 500 በጥልቀት የተወራረዱ የተጫዋች ማስቀመጫ ፋይሎች
- `mk48`፦ 1,000 የቀጥታ ጊዜ ኢንቲቲ እና የመሬት ለውጥ ፍሬሞች

## ግምገማውን መሥራት

በNative እና Wasm-GC ስር የrelease መደበኛ ሙከራን በተናጠል አስኬዱ፦

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

ሁሉንም የኮድ/ዲኮድ ዙር ማረጋገጫዎችን እና `@bench` ስሜን ቴስቶችን አስኬዱ፦

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## የአፈጻጸም ትንተና እና ግራፎችን ማመንጨት

የNative Time Profiler የሙቀት ነጥብ ናሙናዎችን አሰባስቡ（macOS `xctrace`）፦

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC የጽሑፍ መካከለኛ ኮድ（WAT）ን አውጥታ የውስጥ ማስገቢያ እና የወሰን ምርመራዎችን ትንተና አድርጉ፦

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

የሦስቱ ላይብረሪዎችን ማነጻጸር SVG ግራፎችን በአካባቢው ይመልከቱ ወይም አውጥታችሁ፣ ከዚያም የግምገማ ሰነዱን ያዘምኑ፦

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
