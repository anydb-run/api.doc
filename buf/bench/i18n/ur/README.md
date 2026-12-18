# buf/bench

اعلیٰ کارکردگی والے بائٹ بفرز اور زیرو کاپی اسکیننگ کا بنچ مارکنگ سوت، جس میں [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` اور `ReadBuf`) کا سٹینڈرڈ لائبریری کے `@buffer.Buffer`، `BytesView` اور اسکیلر پارسنگ امپلیمنٹیشنز کے ساتھ موازنہ کیا جاتا ہے۔

## چلانے کا طریقہ

Native یا Wasm-GC کے تحت release بنچ مارک چلائیں:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

بنچ مارک اسکریپٹ کے ذریعے چلا کر موازناتی چارٹ یا ہاٹ اسپاٹ پروفائلنگ آؤٹ پٹ حاصل کریں:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## بنچ مارک ٹیسٹ اشیاء

- `push_u32_le_4k` / `push_u64_le_4k`: لمٹو اینڈین 32 بٹ اور 64 بٹ بے نشان صحیح اعداد کی بڑی مقدار میں لکھائی
- `push_bytes_64k` / `push_utf8_4k`: بڑے بائٹ اسلائیسز کا الحاق اور ASCII/UTF-8 اسٹرنگز کی انکوڈنگ کے ساتھ لکھائی
- `frame_mux_4k`: لمبائی کی بعد از تکمیل ترمیم (`patch_uint32_le`) کے ساتھ متعدد فریمز کے بائنری پیکیٹس کا مشترکہ لکھائی عمل
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` میں ایک بائٹ (`\n`) اور لائن بریک (`\r\n`) کی تیز رفتار تلاش
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` کے ذریعے ASCII دسویں بنیاد والے صحیح اعداد کی بڑی مقدار میں پارسنگ
