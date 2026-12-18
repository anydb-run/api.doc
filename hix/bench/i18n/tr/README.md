# hix/bench

`hix` RPC çerçevesi için mikro referans ve uçtan uca zamanlama performans test paketi; hat protokolü kodlama/çözme, Cookie kodlama ve sunucu tarafı eşzamanlı istek dağıtımını kapsar; Rust'un yerel `hix` referans uygulamasıyla karşılaştırma içerir.

Temel bileşenler [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ve [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) dizinlerinde yer almaktadır.

## Çalıştırma Yöntemleri

Native veya Wasm-GC altında release referans testlerini çalıştırın:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC ve Rust kontrol grubu için tüm referans testlerini çalıştırıp özet çıktısını alın:

```bash
bun ./hix/bench/script/run.js
```

## Değerlendirme Kalemleri

- `frame_encode_16` / `frame_encode_into_16`: Toplu yanıt çerçevelerinin bağımsız kodlanması ve arabellek yeniden kullanımıyla kodlama
- `frame_decode_16` / `frame_decode_view_16`: Toplu yanıt çerçevelerinin tam çözme işlemi ve sıfır kopyalamalı görünüm gezintisi
- `call_li_roundtrip_8`: `CallLi` toplu isteklerinin `icode` kodlama/çözme ve parametre doğrulama gidiş-dönüşü
- `b64url_roundtrip_64`: Cihaz Cookie'lerinin base64url kodlama/çözme iş hacmi
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: Tekil çağrı, eşzamanlı toplu çağrılar ve sunucu tarafı akışlı gönderimlerin uçtan uca zamanlaması
- `cookie_i_existing`: `CookieI` ara katmanını bağlayarak geçerli bir cihaz Cookie'si ile tam RPC bağlantı süresi
