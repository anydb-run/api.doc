# hix/bench

`hix` RPC фреймворкийн микро-бенчмарк болон төгсгөлөөс төгсгөлд хандах хуваарилалтын гүйцэтгэлийн тестийн багц бөгөөд шугаман протоколын кодчлол, декодчлол, Cookie кодчлол, сервер талын зэрэгцээ хүсэлт тархах аргыг хамарна. Мөн Rust-ын угаас `hix` лавлагаа хэрэгжүүлэлттэй харьцуулна.

Гол бүрэлдэхүүн хэсгүүдийг [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) болон [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) дээрээс үзнэ үү.

## Ажиллуулах арга

Native эсвэл Wasm-GC дор release бенчмаркийг ажиллуулах:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC болон Rust-ын хяналтын бүлгийн бүх бенчмаркийг ажиллуулж, нэгтгэсэн дүнг гаргах:

```bash
bun ./hix/bench/script/run.js
```

## Үнэлгээний заалтууд

- `frame_encode_16` / `frame_encode_into_16`: олон хариуны фреймийг бие даан кодчлох болон буферийг дахин ашиглан кодчлох
- `frame_decode_16` / `frame_decode_view_16`: олон хариуны фреймийг бүрэн декодлох болон тэг копировалттай үзэгдлээр давтах
- `call_li_roundtrip_8`: `CallLi` олон хүсэлтийн `icode` кодчлол, декодчлол болон параметрийн шалгалтын бүрэн эргэлт
- `b64url_roundtrip_64`: төхөөрөмжийн Cookie-ийн base64url кодчлол, декодчлолын дамжуулах чадвар
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: нэг удаагийн нэг параметртэй дуудлага, зэрэгцээ олон дуудлага болон сервер талын урсгал дамжуулалтын төгсгөлөөс төгсгөлд хандах хуваарилалт
- `cookie_i_existing`: `CookieI` дунд зэргийн хэрэгслийг холбож, хууль ёсны төхөөрөмжийн Cookie-ийг агуулсан бүрэн RPC зам чанарын зарцуулах хугацаа
