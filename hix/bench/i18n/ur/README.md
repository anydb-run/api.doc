# hix/bench

`hix` RPC فریم ورک کے مائیکرو بینچ مارک اور اینڈ ٹو اینڈ شیڈولنگ کارکردگی کے ٹیسٹ سوٹ، جس میں لائن پروٹوکول کی انکوڈنگ/ڈیکوڈنگ، کوکی انکوڈنگ اور سرور سائیڈ متوازی درخواستوں کی تقسیم شامل ہے، اور اس کا موازنہ Rust کی مقامی `hix` حوالہ عملدرآمد سے کیا گیا ہے۔

مرکزی اجزا [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)، [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) اور [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) میں موجود ہیں۔

## چلانے کا طریقہ

Native یا Wasm-GC کے تحت release بینچ مارک چلائیں:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native، Wasm-GC اور Rust کے کنٹرول گروپ کے مکمل بینچ مارک چلا کر خلاصہ آؤٹ پٹ کریں:

```bash
bun ./hix/bench/script/run.js
```

## جائزے کے پیمانے

- `frame_encode_16` / `frame_encode_into_16`: بچے ہوئے جوابی فریموں کی الگ انکوڈنگ اور بفر کے دوبارہ استعمال سے انکوڈنگ
- `frame_decode_16` / `frame_decode_view_16`: بچے ہوئے جوابی فریموں کی مکمل ڈیکوڈنگ اور زیرو کاپی ویو کے ذریعے ٹریول
- `call_li_roundtrip_8`: `CallLi` بچے ہوئے درخواستوں کا `icode` انکوڈنگ/ڈیکوڈنگ اور پیرامیٹر کی جانچ کا مکمل دورہ
- `b64url_roundtrip_64`: ڈیوائس کوکی کی base64url انکوڈنگ/ڈیکوڈنگ کی تھروپٹ
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: ایک بار یونری کال، متوازی بچے ہوئے کالز اور سرور سائیڈ اسٹریمنگ پش کا اینڈ ٹو اینڈ شیڈولنگ
- `cookie_i_existing`: `CookieI` مڈل ویئر منسلک کرکے جائز ڈیوائس کوکی کے ساتھ مکمل RPC لنک کا وقت
