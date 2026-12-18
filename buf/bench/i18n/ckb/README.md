# buf/bench

کۆمەڵەی بنەمای پێوانەکردنی بفرەری بایتی بەرزکارایی و پشکنینی بێ‌کۆپیکردن، کە [buf](https://github.com/anydb-run/api/tree/main/buf) (بۆ `ByteBuf` و `ReadBuf`) لەگەڵ `@buffer.Buffer`ی کتێبخانەی ستاندارد، `BytesView` و جێبەجێکردنی شیکردنەوەی ئاسکالار بەراورد دەکات.

## شێوازی جێبەجێکردن

بنەمای پێوانەکردنی release لە ژێر Native یان Wasm-GCدا جێبەجێ بکە:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

بە سکریپتی بنەمای پێوانەکردن جێبەجێ بکە و نەخشەی بەراورد یان وردبینی خاڵە گەرمەکان دەربخە:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## بابەتەکانی هەڵسەنگاندن

- `push_u32_le_4k` / `push_u64_le_4k`: نووسینی کۆمەڵەیی ژمارە بێ‌نیشانە 32 و 64 بیتییەکان بە ڕیزبەندی little-endian
- `push_bytes_64k` / `push_utf8_4k`: زیادکردنی بڕگەی بایتی گەورە و نووسینی کۆدکردنی زنجیرەی ASCII/UTF-8
- `frame_mux_4k`: نووسینی پێکەوەدەربرینی پاکێتی باینریی فرە-فریم بە ڕاپڕاندنی درێژی (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: پشکنینی خێرای یەک بایت (`\n`) و هێڵی نوێ (`\r\n`) بە `ReadBuf`
- `parse_i64_64x18`: شیکردنەوەی کۆمەڵەیی ژمارە دەهێشتییە ASCIIیەکان بە `ReadBuf::parse_ascii_int64`
