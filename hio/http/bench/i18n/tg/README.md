# http/bench

Маҷмӯи микробенчмаркҳои ҷузъҳои асосии протоколи HTTP, қатори миёнаравҳо ва хидматҳои конвейерии HTTP/1.1, ки барои чен кардани вақти таҳлили сарлавҳаҳои дархост, тақсимоти роҳнамоӣ ва коркарди пайвастҳои қубури хотирӣ истифода мешавад.

Шамил сохтани [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ва [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); муқоисаи воқеии TCP-и ҳалқагирӣ дар [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) бинед.

## Тарзи иҷро

Микробенчмаркҳои HTTP-и сатҳи хотирӣро дар муҳити Native ё Wasm-GC иҷро кунед:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Микробенчмаркҳои Native ва Wasm-GC-ро бо як клик иҷро карда, санҷиши муқоисавии TCP-и ҳалқагириро иҷро кунед:

```bash
bun ./http/bench/script/run.js
```

## Бандҳои арзёбӣ

- `headers_get_set_64`: амалҳои ҷустуҷӯ, муайянкунии ва нест кардани `Headers`, ки ба ҳолати ҳарфҳо беэътиборанд
- `cookie_get_multi_64`: `@base.cookie_get` аз сарлавҳаи дархости `Cookie` бо чанд ҷуфти калиду арзиш майдони муайянро мебарояд
- `router_mw_put_16`: тақсимоти роҳнамоии `PUT` тавассути стеккани миёнаравҳои `Cors`, `RealIp` ва `TraceLog` дар `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: коркарди дархостҳои конвейерии HTTP/1.1 аз навъҳои `GET` ва `PUT` тавассути `@h1.serve_conn` дар қубури хотирӣ
