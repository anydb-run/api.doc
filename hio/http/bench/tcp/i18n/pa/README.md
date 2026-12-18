# http/bench/tcp

HTTP/1.1 ਲੂਪਬੈਕ TCP ਸਰਵਰ ਥਰੋਪੁੱਟ ਤੁਲਨਾਤਮਕ ਬੈਂਚਮਾਰਕ—ਇੱਕੋ ਲੋਕਲ ਲੂਪਬੈਕ ਉੱਤੇ ਸਮਕਾਲੀ ਲੋਡ ਟੈਸਟ ਕਰਕੇ ਸਵੈ-ਵਿਕਸਿਤ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ਅਤੇ ਅਧਿਕਾਰਤ `moonbitlang/core/async/http` ਸਰਵਰ ਕਾਰਗੁਜ਼ਾਰੀ ਦੀ ਤੁਲਨਾ ਕੀਤੀ ਜਾਂਦੀ ਹੈ।

ਮੈਮੋਰੀ-ਲੈਵਲ ਮਾਈਕਰੋ-ਬੈਂਚਮਾਰਕ ਲਈ [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) ਵੇਖੋ।

## ਚਲਾਉਣ ਦਾ ਢੰਗ

ਇਹ ਬੈਂਚਮਾਰਕ ਕੇਵਲ Native ਟਾਰਗੇਟ ਨੂੰ ਸਮਰਥਨ ਦਿੰਦਾ ਹੈ; ਇਸਨੂੰ ਸਿੱਧਾ ਚਲਾਇਆ ਜਾ ਸਕਦਾ ਹੈ ਜਾਂ ਸੰਖੇਪ ਸਕ੍ਰਿਪਟ ਰਾਹੀਂ ਥਰੋਪੁੱਟ ਤੁਲਨਾ ਦਾ ਆਉਟਪੁੱਟ ਲਿਆ ਜਾ ਸਕਦਾ ਹੈ:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## ਮੁਲਾਂਕਣ ਪ੍ਰੋਜੈਕਟ

- `tcp_get_c1_300`: ਇੱਕੋ ਪਰਸਿਸਟੈਂਟ ਕਨੈਕਸ਼ਨ ਰਾਹੀਂ ਲਗਾਤਾਰ `GET /health` ਰਿਕਵੈਸਟ
- `tcp_get_c16_1600`: ਕਈ ਸਮਕਾਲੀ ਪਰਸਿਸਟੈਂਟ ਕਨੈਕਸ਼ਨਾਂ ਰਾਹੀਂ `GET /health` ਰਿਕਵੈਸਟ
- `tcp_put128_c16_1600`: ਕਈ ਸਮਕਾਲੀ ਪਰਸਿਸਟੈਂਟ ਕਨੈਕਸ਼ਨਾਂ ਰਾਹੀਂ 128 ਬਾਈਟ ਪੇਲੋਡ ਵਾਲੀਆਂ `PUT /echo` ਈਕੋ ਰਿਕਵੈਸਟਾਂ ਭੇਜਣਾ
