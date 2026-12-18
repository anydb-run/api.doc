# ihash

کتێبخانەیەکی خێرای هاش، XOF و ڕەوتی کلیلە گەڕاوەکان، کە لەسەر بنەمای فەنکشنی خولەکانی AES و پێچانەوەی دارانەی چەند-چینیی SIMD دروست کراوە؛ ڕەفتارەکەی لەگەڵ پرۆتۆکۆلی [ihash](https://github.com/u220/ihash)ی Rust هاوتایە و دەرئەنجامی بیتەکانی هەموو ئامانجەکانی backend یەکسانە.

ئامانجەکانی Native، ARMv8 Crypto AES و x86_64 AVX-512 VAES / AES-NI بەکاردەهێنن (لە کاتی ڕێکخستن دابەش دەکرێن و بۆ پرۆسێسەرە بێ-فەرمانی هاردوێرییەکان بە ڕێگەی scalar دەگەڕێنەوە)؛ ئامانجی Wasm، SIMD128 VPERM AES چالاک دەکات؛ ئامانجەکانی Wasm-GC و JS، T-Table AES بەبێ هیچ تەرخانکردنێکی heap ڕێکدەخەن. هەروەها هەشتی چەند-پانی، هاشی زیادکەرەوەی `Hasher` و خوێنەرەوەی ڕەوتی کلیلەکانی `Stream` کە پشتگیری لە `seek` / `fork` دەکات، دابین دەکات.

## نموونەی بەکارهێنان

لە `moon.pkg` دا هێنە ناوەوە:

```moonbit
import {
  "anydb/api/ihash",
}
```

هەشتی چەند پانییەک هەژمار بکە، بە شێوەی ڕەوتی زیادکەرەوە بنووسە و ڕەوتی کلیلە دیاریکراوەکان دروست بکە:

```moonbit
// هەژمارکردنی هەشتی 64 بیت و 256 بیت بە یەک جار
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// نووسینی زیادکەرەوەی ڕەوتی چەند جۆرە scalar و byte slice
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// دروستکردنی ڕەوتی کلیلی گەڕاوە و شاخەبەندی‌کراو (seek و fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ڕوونکردنەوەی ڕووکارەکان

### هەژمارکردنی هەشت

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: `BytesView`ێکی zero-copy وەرگرن و بە هەڵبژاردە `seed` دیاری بکەن؛ هەشتی little-endian بە پانییە جیاوازەکان هەژمار دەکەن
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: ڕووکاری zero-copy بۆ هەژمارکردنی هەشت لەسەر `FixedArray[Byte]`

### نووسینی زیادکەرەوە و ڕەوتی کلیلی ڕەوتی

- `Hasher`: `Hasher(seed?)`، `reset()`، `write_byte`، `write_uint16`، `write_uint32`، `write_uint64`، `write_uint128`، `update(view)`، `finalize`، `finalize_uint128`
- `Stream`: `Stream(data, seed?)`، `from_root(root)`، `root()`، `position()`، `seek(pos)`، `fork(label)`، `fill(dst, offset?, length?)`، `fill_uint64(dst, offset?, length?)`، `xor_in_place(buf, offset?, length?)`، `next_uint64()`

## هەڵسەنگاندنی کارایی

${ ./bench.md }

کۆدی سەرچاوەی هەڵسەنگاندن و سکریپتی وێنەکێشان لە [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) دەبینرێن.
