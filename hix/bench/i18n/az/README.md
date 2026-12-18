# hix/bench

`hix` RPC çərçivəsi üçün mikrobenchmark və ucdan-uca planlaşdırma performans test dəsti; xətt protokolu kodlaşdırma və açma, Cookie kodlaşdırma, eləcə də server tərəfində paralel sorğuların paylanmasını əhatə edir və Rust-ın yerli `hix` istinad tətbiqi ilə müqayisə aparır.

Əsas komponentlər [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) və [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) qovluqlarında yerləşir.

## İşəsalma qaydası

Native və ya Wasm-GC rejimində release benchmarkını işə salın:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC və Rust müqayisə qrupu üçün bütün benchmarkları işlədib ümumi nəticəni çıxarın:

```bash
bun ./hix/bench/script/run.js
```

## Qiymətləndirmə göstəriciləri

- `frame_encode_16` / `frame_encode_into_16`: cavab çərçivələrinin toplu şəkildə müstəqil kodlaşdırılması və buferlərin təkrar istifadəsi ilə kodlaşdırma
- `frame_decode_16` / `frame_decode_view_16`: cavab çərçivələrinin toplu şəkildə tam açılması və sıfır kopyalama görünüşü ilə traversiya
- `call_li_roundtrip_8`: `CallLi` toplu sorğularının `icode` kodlaşdırma və açılması, eləcə də parametrlərin yoxlanılması üzrə gediş-gəliş
- `b64url_roundtrip_64`: cihaz Cookie-sinin base64url kodlaşdırma və açılması üzrə məhsuldarlıq
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: tək unary çağırış, paralel toplu çağırışlar və server tərəfindən axınla göndərilmənin ucdan-uca planlaşdırılması
- `cookie_i_existing`: `CookieI` middleware-inin qoşulduğu və qüvvədə olan cihaz Cookie-si daşıyan tam RPC zəncirinin icra müddəti
