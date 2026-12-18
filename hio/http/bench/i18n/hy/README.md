# http/bench

HTTP արձանագրության հիմնական բաղադրիչների, միջնորդավորման շղթաների և HTTP/1.1 պայփլայնինգի ծառայությունների միկրոբենչմարքի հավաքածու, չափող հարցման գլխավորների վերլուծման, ուղղորդման բաշխման և հիշողության պայփլայնային կապերի մշակման ժամանակը։

Ընդգրկում է [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) և [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)։ Իրական լուպբեք TCP համեմատությունը տե՛ս [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp)։

## Գործարկման եղանակը

Native կամ Wasm-GC միջավայրում գործարկել հիշողության մակարդակի HTTP միկրոբենչմարքերը․

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Մեկ հրամանով գործարկել Native-ի, Wasm-GC-ի միկրոբենչմարքերը և լուպբեք TCP համեմատական թեստը․

```bash
bun ./http/bench/script/run.js
```

## Բենչմարքի առարկաներ

- `headers_get_set_64`․ `Headers`-ի մեծ/փոքրատառերի նկատմամբ անզգայուն որոնման, սահմանման և ջնջման գործողություններ
- `cookie_get_multi_64`․ `@base.cookie_get`-ով բազմաթիվ բանալի-արժեքային `Cookie` հարցման գլխավորից նշված դաշտի արժեքի քաղում
- `router_mw_put_16`․ `Router`-ի՝ `Cors`, `RealIp` և `TraceLog` միջնորդավորման կուտակով անցնող `PUT` ուղղորդման բաշխում
- `h1_pipe_get_20` / `h1_pipe_put_10`․ `@h1.serve_conn`-ի կողմից հիշողության պայփլայնային կապի վրա HTTP/1.1 պայփլայնինգով `GET` և `PUT` հարցումների մշակում
