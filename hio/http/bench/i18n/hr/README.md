# http/bench

Osnovne komponente protokola HTTP, cjevovodi posredničkog softvera i mikrobenchmarkski paket za pipeline servise HTTP/1.1; mjeri vrijeme parsiranja zaglavlja zahtjeva, distribucije putem rutera i obrade veza u memorijskim cjevovodima.

Obuhvaća [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) i [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); usporedbu s stvarnim TCP-om u loopback okruženju pogledajte u [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Način pokretanja

Pokretanje memorijskih HTTP mikrobenchmarks u Native ili Wasm-GC okruženju:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Jednom naredbom pokretanje Native i Wasm-GC mikrobenchmarks te usporednog TCP loopback testa:

```bash
bun ./http/bench/script/run.js
```

## Stavke testiranja

- `headers_get_set_64`: operacije upita, postavljanja i brisanja za `Headers` neosjetljive na veličinu slova
- `cookie_get_multi_64`: `@base.cookie_get` izdvaja zadano polje iz zaglavlja zahtjeva `Cookie` s više ključ-vrijednosnih parova
- `router_mw_put_16`: distribucija `PUT` zahtjeva putem `Router`-a kroz stek posredničkog softvera `Cors`, `RealIp` i `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: obrada HTTP/1.1 pipeline zahtjeva `GET` i `PUT` putem `@h1.serve_conn` u memorijskom cjevovodu
