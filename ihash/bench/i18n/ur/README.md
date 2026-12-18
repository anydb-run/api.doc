# ihash/bench

غیر کریپٹوگرافک ہائی اسپڈ ہیشنگ اور کی اسٹریم جنریشن کا بنچ مارکنگ سوئٹ، جو [ihash](https://github.com/anydb-run/api/tree/main/ihash) کا تھرو پٹ MoonBit اسٹینڈرڈ لائبریری `Hasher` اور Rust ریفرنس امپلیمنٹیشن کے مقابلے میں دیکھتا ہے۔

## چلانے کا طریقہ

Native یا Wasm-GC کے تحت release بنچ مارک چلائیں:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust کنٹرول گروپ اور MoonBit کراس-ٹارگٹ جامع جائزہ چلائیں:

```bash
bun ./ihash/bench/script/run.js
```

موازنے کے SVG چارٹس کا پیش منظر دیکھیں یا تیار کریں، نیز پرفارمنس پروفائلنگ چلائیں:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## جائزے کے پیرامیٹرز

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: مختلف ان پٹ بائٹ لمبائیوں پر `@ihash.hash64` اور اسٹینڈرڈ لائبریری `Hasher` کے ڈائجسٹ تھرو پٹ کا موازنہ
- `stream_1m`: `@ihash.Stream::fill` کے ذریعے مسلسل 1 MiB تصنعی بے ترتیب کی اسٹریم بنانے کا تھرو پٹ
