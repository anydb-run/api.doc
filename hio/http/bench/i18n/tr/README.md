# http/bench

HTTP protokolünün temel bileşenleri, ara katman boru hatları ve HTTP/1.1 boru hattı hizmetleri için mikro performans test paketi; istek başlıklarının ayrıştırılması, yönlendirme dağıtımı ve bellek boru hattı bağlantı işleme sürelerini ölçer.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ve [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) modüllerini kapsar; gerçek döngüsel TCP karşılaştırması için [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) dizinine bakınız.

## Çalıştırma Yöntemleri

Bellek düzeyinde HTTP mikro performans testlerini Native veya Wasm-GC altında çalıştırın:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC mikro performans testlerini ve döngüsel TCP karşılaştırma testini tek komutla çalıştırın:

```bash
bun ./http/bench/script/run.js
```

## Değerlendirme Projeleri

- `headers_get_set_64`: `Headers` nesnesinde büyük/küçük harf duyarlı olmayan sorgulama, ayarlama ve silme işlemleri
- `cookie_get_multi_64`: `@base.cookie_get` ile çoklu anahtar-değer çifti içeren `Cookie` istek başlığından belirtilen alanları çıkarma
- `router_mw_put_16`: `Router`'ın `Cors`, `RealIp` ve `TraceLog` ara katman yığınından geçen `PUT` yönlendirme dağıtımı
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` ile bellek boru hattı üzerinde HTTP/1.1 boru hattı `GET` ve `PUT` isteklerinin işlenmesi
