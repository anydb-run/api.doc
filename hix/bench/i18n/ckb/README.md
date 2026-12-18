# hix/bench

کۆمەڵە تاقیکردنەوەی مایکرۆبێنچمارک و کارایی ڕێکخستنی کۆتایی‌بەکۆتایی بۆ فڕیم‌وێرکی RPCـی `hix`، کە کۆدکردن و کۆدشکاندنی پرۆتۆکۆڵی وایەر، کۆدکردنی Cookie و دابەشکردنی داواکارییە هاوکاتەکانی لای سێرڤەر لەخۆ دەگرێت، هەروەها بەراوردی لەگەڵ جێبەجێکردنی سەرچاوەی ڕەسەنی `hix`ـی Rust دەکات.

پێکهاتە سەرەکییەکان لە [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)، [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) و [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) دەدرێن.

## شێوازی جێبەجێکردن

جێبەجێکردنی بێنچمارکی release لە ژێر Native یان Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

جێبەجێکردنی کۆمەڵە تەواوی بێنچمارکەکانی Native، Wasm-GC و گرووپی بەراوردی Rust و دەرچوونی پوختە:

```bash
bun ./hix/bench/script/run.js
```

## بابەتەکانی هەڵسەنگاندن

- `frame_encode_16` / `frame_encode_into_16`：کۆدکردنی سەربەخۆی چوارچێوەی وەڵامی کۆمەڵەیی و کۆدکردن بە دووبارە بەکارهێنانی بوفەر
- `frame_decode_16` / `frame_decode_view_16`：کۆدشکاندنی تەواوی چوارچێوەی وەڵامی کۆمەڵەیی و پێوانەکردنی بینینی بێ‌کۆپیکردن
- `call_li_roundtrip_8`：کۆدکردن و کۆدشکاندنی `icode`ـی داواکارییە کۆمەڵەییەکانی `CallLi` و گەڕاندنی دوولایەنەی پشتڕاستکردنەوەی پارامەتەرەکان
- `b64url_roundtrip_64`：ڕەوتی کۆدکردن و کۆدشکاندنی base64url بۆ Cookieـی ئامێر
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：ڕێکخستنی کۆتایی‌بەکۆتایی بۆ بانگکردنی تەکی، بانگکردنە کۆمەڵەییە هاوکاتەکان و ناردنی ڕەوتی لای سێرڤەر
- `cookie_i_existing`：ماوەی تەواوی پەیوەندیی RPC بۆ بارکردنی میدلوەیری `CookieI` و هەڵگرتنی Cookieـی ڕەوای ئامێر
