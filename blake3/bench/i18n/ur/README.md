# blake3/bench

BLAKE3 کریپٹوگرافک ہیش اور بلاک سب ٹری جمع کرنے کی کارکردگی کا معیاری جائزہ، جو کراس ٹارگٹ تھروپٹ کی پیمائش کرتا ہے اور سرکاری Rust `blake3` اور `b3_tree` کے ساتھ موازنہ کرتا ہے۔

مرکزی لائبریری [blake3](https://github.com/anydb-run/api/tree/main/blake3) میں موجود ہے، عمومی معیاری ٹول [bench](https://github.com/anydb-run/api/tree/main/bench) میں دیکھا جا سکتا ہے۔

## چلانے کا طریقہ

Native یا Wasm-GC کے تحت release معیاری ٹیسٹ چلائیں (JSON پیمانے کے نتائج ظاہر ہوں گے):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust کنٹرول گروپ اور MoonBit کے کراس-ٹارگٹ جامع جائزے چلائیں:

```bash
bun ./blake3/bench/script/run.js
```

مقامی طور پر پیشگی پیش کردہ دیکھیں یا موازنہ کرنے والے SVG چارٹ بنائیں، نیز ہاٹ اسپاٹ سمپلنگ اور WAT تجزیہ چلائیں:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## جائزے کے پیمانے

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: مختلف ان پٹ سائز پر `@blake3.hash` کی ایک بار سمری تھروپٹ
- `hash_blocks_4m`: بڑے پیلوڈ پر `@blake3.hash_blocks` کی جانب سے تمام سب بلاک ہیشز کے اخراج میں لگنے والا وقت
- `merge_root`: سب بلاک سمریز کے ایری کو Merkle ٹری میں جمع کرنے کے لیے `@blake3.merge_root` کو لگنے والا وقت
