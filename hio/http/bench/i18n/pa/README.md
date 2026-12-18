# http/bench

HTTP ਪ੍ਰੋਟੋਕੋਲ ਦੇ ਮੂਲ ਘਟਕ, ਮਿਡਲਵੇਅਰ ਪਾਈਪਲਾਈਨ ਅਤੇ HTTP/1.1 ਪਾਈਪਲਾਈਨ ਸੇਵਾ ਮਾਈਕਰੋ-ਬੈਂਚਮਾਰਕ ਸੂਟ, ਜੋ ਰਿਕਵੈਸਟ ਹੈਡਰ ਪਾਰਸਿੰਗ, ਰੂਟਿੰਗ ਡਿਸਟ੍ਰਿਬਿਊਸ਼ਨ ਅਤੇ ਮੈਮੋਰੀ ਪਾਈਪ ਕਨੈਕਸ਼ਨ ਪ੍ਰੋਸੈਸਿੰਗ ਦੇ ਸਮੇਂ ਦਾ ਮਾਪ ਕਰਦਾ ਹੈ।

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ਅਤੇ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ਨੂੰ ਸ਼ਾਮਲ ਕਰਦਾ ਹੈ; ਵਾਸਤਵਿਕ ਲੂਪਬੈਕ TCP ਤੁਲਨਾ ਲਈ [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) ਵੇਖੋ।

## ਚਲਾਉਣ ਦਾ ਢੰਗ

Native ਜਾਂ Wasm-GC ਹੇਠ ਮੈਮੋਰੀ-ਲੈਵਲ HTTP ਮਾਈਕਰੋ-ਬੈਂਚਮਾਰਕ ਚਲਾਓ:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

ਇੱਕ ਕਲਿੱਕ ਨਾਲ Native, Wasm-GC ਮਾਈਕਰੋ-ਬੈਂਚਮਾਰਕ ਅਤੇ ਲੂਪਬੈਕ TCP ਤੁਲਨਾਤਮਕ ਟੈਸਟ ਚਲਾਓ:

```bash
bun ./http/bench/script/run.js
```

## ਮੁਲਾਂਕਣ ਪ੍ਰੋਜੈਕਟ

- `headers_get_set_64`: `Headers` ਦੇ ਕੇਸ-ਅਨਸੈਂਸਟਿਵ ਪੁੱਛਗਿੱਛ, ਸੈੱਟ ਅਤੇ ਡਿਲੀਟ ਓਪਰੇਸ਼ਨ
- `cookie_get_multi_64`: `@base.cookie_get` ਰਾਹੀਂ ਮਲਟੀ-ਕੀ-ਵੈਲਿਊ `Cookie` ਰਿਕਵੈਸਟ ਹੈਡਰ ਤੋਂ ਨਿਰਧਾਰਤ ਫੀਲਡ ਨਿਕਾਲਣਾ
- `router_mw_put_16`: `Router` ਵੱਲੋਂ `Cors`, `RealIp` ਅਤੇ `TraceLog` ਮਿਡਲਵੇਅਰ ਸਟੈਕ ਰਾਹੀਂ `PUT` ਰੂਟਿੰਗ ਡਿਸਟ੍ਰਿਬਿਊਸ਼ਨ
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` ਵੱਲੋਂ ਮੈਮੋਰੀ ਪਾਈਪ ਉੱਤੇ HTTP/1.1 ਪਾਈਪਲਾਈਨ ਕੀਤੇ `GET` ਅਤੇ `PUT` ਰਿਕਵੈਸਟਾਂ ਦੀ ਪ੍ਰੋਸੈਸਿੰਗ
