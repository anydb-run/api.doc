# icode/bench

کۆمەڵەی تاقیکردنەوەی بنەڕەتیی سێریالکردنی MoonBit، کە لەسەر هەمان کۆمەڵەدراوەکان کارایی و قەبارەی `icode`، `moonbitlang/protobuf` و کتێبخانەی ستانداردی `@json` بەراورد دەکات.

## کۆمەڵەدراوەکانی تاقیکردنەوە

- `log`：١٠ هەزار تۆماری پێداچوونەوەی پێکهاتەدار
- `mesh`：٢٥ هەزار گۆشەی سێگۆشەیی 3D
- `minecraft_savedata`：٥٠٠ داتای هەڵگرتنی یاریکەر بە پێکهاتەی قووڵی نەستەبەنەست
- `mk48`：١ هەزار فریمی نوێکردنەوەی ڕاستەوخۆی بوونەوەر و زەوی

## جێبەجێکردنی هەڵسەنگاندن

بە جیا لە ژێر Native و Wasm-GC تاقیکردنەوەی بنەڕەتیی release جێبەجێ بکە:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

هەموو پشکنینەکانی گەڕاندنەوەی کۆدکردن/کۆدکردنەوە و تاقیکردنەوەی smokeی `@bench` جێبەجێ بکە:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## شیکاریی کارایی و دروستکردنی هێڵکاری

نموونە گەرمەکانی Native Time Profiler کۆبکەرەوە (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

کۆدی ناوەندیی دەقی Wasm-GC (WAT) دەربهێنە بۆ شیکردنەوەی inline و پشکنینی سنوور:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

لە ناوخۆ پێشبینین بکە یان هێڵکاریی SVGی بەراوردی سێ کتێبخانە باربکە و بەڵگەنامەی هەڵسەنگاندن نوێ بکەرەوە:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
