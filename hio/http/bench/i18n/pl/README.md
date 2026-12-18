# http/bench

Zestaw mikrotestów wydajności dla podstawowych komponentów protokołu HTTP, potoku middleware oraz usług HTTP/1.1 z pipeline'owaniem, mierzący czas parsowania nagłówków żądań, dystrybucji routingu i obsługi połączeń w potokach pamięci.

Obejmuje [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) oraz [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); rzeczywiste porównanie z pętlą zwrotną TCP znajduje się w [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Sposób uruchamiania

Uruchom mikrotesty wydajności HTTP na poziomie pamięci w środowisku Native lub Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Uruchom jednym poleceniem mikrotesty w trybach Native i Wasm-GC oraz test porównawczy z pętlą zwrotną TCP:

```bash
bun ./http/bench/script/run.js
```

## Testowane operacje

- `headers_get_set_64`: operacje odczytu, ustawiania i usuwania w `Headers` bez rozróżniania wielkości liter
- `cookie_get_multi_64`: `@base.cookie_get` wyodrębnia określone pola z nagłówka żądania `Cookie` zawierającego wiele par klucz-wartość
- `router_mw_put_16`: dystrybucja żądania `PUT` przez `Router` ze stosami middleware `Cors`, `RealIp` i `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: obsługa żądań HTTP/1.1 z pipeline'owaniem metodami `GET` i `PUT` w `@h1.serve_conn` na potokach pamięci
