# icode/bench

مونبِٹ سیریلائزیشن بنچ مارک ٹیسٹ سوئٹ، ایک ہی ڈیٹا سیٹ کے تحت `icode`، `moonbitlang/protobuf` اور اسٹینڈرڈ لائبریری `@json` کی کارکردگی اور حجم کا موازنہ۔

## ٹیسٹ ڈیٹا سیٹس

- `log`: 10 ہزار سٹرکچرڈ ایکسیس لاگ ریکارڈ
- `mesh`: 25 ہزار 3D ٹرائی ایگل ویرٹیکس میش
- `minecraft_savedata`: 500 گہرے اندرونی تہوں والے پلیئر سیو فائل
- `mk48`: 1 ہزار ریئل ٹائم اینٹٹی اور ٹیرین اپڈیٹ فریمز

## بنچ مارکس چلانا

Native اور Wasm-GC دونوں کے تحت ریلیز بنچ مارکس چلائیں:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

تمام انکوڈ/ڈیکوڈ راؤنڈ ٹریپ ویلیڈیشن اور `@bench` سموک ٹیسٹس چلائیں:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## کارکردگی پروفائلنگ اور چارٹ جنریشن

Native ٹائم پروفائلر کے ہوٹ اسپوٹ نمونے جمع کریں (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC ٹیکسٹ انٹر میڈیٹ کوڈ (WAT) برآمد کریں تاکہ ان لائننگ اور باؤنڈز چیکس کا تجزیہ کیا جا سکے:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

تین لائبریریوں کے موازنے والا SVG چارٹ مقامی طور پر دیکھیں یا اپ لوڈ کریں اور ایوالیویشن دستاویز اپڈیٹ کریں:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
