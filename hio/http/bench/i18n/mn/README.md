# http/bench

HTTP протоколын үндсэн бүрэлдэхүүн хэсэг, интермедварын гал тогоо болон HTTP/1.1-ийн гал тогоолсон үйлчилгээний микро-базны багц. Хүсэлтийн толгойн задлан, маршрутын тараах болон санах ойн гал тогооны холболтын боловсруулалтын зарцуулах хугацааг хэмждэг.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) болон [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) багцуудыг хамарна. Бодит тойрог TCP-ийн харьцуулалтыг [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp)-аас үзнэ үү.

## Ажиллуулах арга

Native эсвэл Wasm-GC дор санах ойн түвшний HTTP микро-базны ажиллуулах:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC микро-базны болон тойрог TCP-ийн харьцуулалтын тестийг нэг товчоор ажиллуулах:

```bash
bun ./http/bench/script/run.js
```

## Үнэлгээний төрөл

- `headers_get_set_64`: `Headers`-ийн том, жижиг үсгээс үл хамаарах хайлт, тохиргоо болон устгалтын үйлдэл
- `cookie_get_multi_64`: `@base.cookie_get` ашиглан олон түлхүүр-хүртээлтэй `Cookie` хүсэлтийн толгойноос тодорхой талбарыг гарган авах
- `router_mw_put_16`: `Router`-ийн `Cors`, `RealIp` болон `TraceLog` интермедварын багцын дундуур өнгөрөх `PUT` маршрутын тараах үйлдэл
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` ашиглан санах ойн гал тогоон дээр HTTP/1.1-ийн гал тогоолсон `GET` болон `PUT` хүсэлтийг боловсруулах
