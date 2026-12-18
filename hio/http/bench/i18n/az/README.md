# http/bench

HTTP protokolunun əsas komponentləri, aralıq proqram xətləri və HTTP/1.1 pipeline xidmətləri üçün mikrobenchmark dəsti; sorğu başlıqlarının emalı, marşrutlaşdırma və yaddaş pipeline bağlantılarının işlənməsi müddətini ölçür.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) və [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) modulalarını əhatə edir; real loopback TCP müqayisəsi üçün [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) bölməsinə baxın.

## İşəsalma qaydası

Yaddaş səviyyəli HTTP mikrobenchmarkını Native və ya Wasm-GC rejimində işlədin:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC mikrobenchmarklarını və loopback TCP müqayisə testini bir kliklə işlədin:

```bash
bun ./http/bench/script/run.js
```

## Qiymətləndirmə parametrləri

- `headers_get_set_64`: `Headers` obyektində böyük/kiçik hərflərdən asılı olmayan axtarış, təyin və silmə əməliyyatları
- `cookie_get_multi_64`: `@base.cookie_get` funksiyası ilə çoxkeyfli `Cookie` sorğu başlığından müəyyən edilmiş sahəni çıxarma
- `router_mw_put_16`: `Router`-ın `Cors`, `RealIp` və `TraceLog` aralıq proqram yığınından keçən `PUT` marşrutlaşdırma əməliyyatı
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` funksiyasının yaddaş pipeline-ı üzərində HTTP/1.1 pipeline `GET` və `PUT` sorğularını emalı
