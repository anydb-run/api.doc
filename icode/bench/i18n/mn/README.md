# icode/bench

MoonBit-ийн сериалчлалын үндсэн тестийн багц нь ижил өгөгдлийн багц дээр `icode`, `moonbitlang/protobuf` болон стандарт сангийн `@json`-ийн гүйцэтгэл, хэмжээг харьцуулна.

## Тестийн өгөгдлийн багц

- `log`：10 мянган бүтэцтэй хандалтын лог
- `mesh`：25 мянган 3D гурвалжны оройн тор
- `minecraft_savedata`：500 ширхэг гүн шаталсан тоглогчийн хадгалалт
- `mk48`：1 мянган бодит цагийн объект болон газрын зураг шинэчлэлтийн кадр

## Үнэлгээний ажиллагаа

Native болон Wasm-GC орчинд тус тус release үндсэн тестийг ажиллуулах：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Бүх кодчлол-декодчлалын харилцан шалгалт болон `@bench`-ийн утаа тестийг ажиллуулах：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Гүйцэтгэлийн шинжилгээ болон график үүсгэх

Native Time Profiler-ийн идэвхтэй түүврийг цуглуулах（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC-ийн текст хэлбэрийн дундын кодыг（WAT）гарган авч, инлайн болон хилийн шалгалтыг шинжилэх：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Орон нутагт үзэх эсвэл гурван сангийн харьцуулалтын SVG графикийг ачаалан, үнэлгээний баримт бичгийг шинэчлэх：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
