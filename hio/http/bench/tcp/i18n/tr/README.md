# http/bench/tcp

HTTP/1.1 döngüsel TCP sunucu iş hacmi karşılaştırma temel ölçümü; aynı yerel döngüsel eşzamanlı yük testi altında, kendi geliştirdiğimiz [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ile resmi `moonbitlang/core/async/http` sunucu tarafı performansları karşılaştırılır.

Bellek seviyesindeki mikro temel ölçümler için [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) adresine bakın.

## Çalıştırma yöntemi

Bu temel ölçüm yalnızca Native hedefini destekler; doğrudan çalıştırılabilir veya özetleme betiği aracılığıyla iş hacmi karşılaştırması çıktısı alınabilir:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Değerlendirme projeleri

- `tcp_get_c1_300`: Tek bir kalıcı bağlantı üzerinden ardışık `GET /health` istekleri
- `tcp_get_c16_1600`: Çoklu eşzamanlı kalıcı bağlantılar üzerinden `GET /health` istekleri
- `tcp_put128_c16_1600`: Çoklu eşzamanlı kalıcı bağlantılar üzerinden 128 baytlık yük içeren `PUT /echo` yankılama istekleri
