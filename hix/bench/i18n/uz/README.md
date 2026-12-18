# hix/bench

`hix` RPC frameworki uchun mikro-benchmark va ucdan-uchga (end-to-end) ishga tushirish unumdorligi sinovlar toʻplami; chiziq protokolini kodlash-dekodlash, Cookie kodlashi hamda server tomonidan parallel soʻrovlarni taqsimlashni qamrab oladi, shuningdek Rustʼning asl `hix` referens-ijrosi bilan taqqoslanadi.

Asosiy komponentlar [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) va [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) boʻlimlarida joylashgan.

## Ishga tushirish usuli

Native yoki Wasm-GC muhitida release benchmarkini ishga tushiring:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC va Rust nazorat guruhi uchun toʻliq benchmarklarni ishga tushirib, umumlashtirilgan natijalarni chiqaring:

```bash
bun ./hix/bench/script/run.js
```

## Baholash koʻrsatkichlari

- `frame_encode_16` / `frame_encode_into_16`: javob kadrlarini ommaviy mustaqil kodlash va buferdan qayta foydalanib kodlash
- `frame_decode_16` / `frame_decode_view_16`: javob kadrlarini toʻliq ommaviy dekodlash va nol nusxalashli koʻrinishlar boʻylab yurish
- `call_li_roundtrip_8`: `CallLi` soʻrovlari toʻplamining `icode` kodlash-dekodlashi hamda parametrlarni tekshirishdan iborat toʻliq aylanish
- `b64url_roundtrip_64`: qurilma Cookieʻsini base64url orqali kodlash-dekodlash oʻtkazish qobiliyati
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: bitta unary chaqiruvi, parallel ommaviy chaqiruvlar hamda server tomonidan oqimli uzatmalarni ucdan-uchga ishga tushirish
- `cookie_i_existing`: `CookieI` middlewareʻini ulab, yaroqli qurilma Cookieʻsini olib yuruvchi toʻliq RPC zanjirining bajarilish vaqti
