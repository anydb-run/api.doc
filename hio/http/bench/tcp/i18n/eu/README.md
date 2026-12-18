# http/bench/tcp

HTTP/1.1 loopback TCP zerbitzarien zama-ahalmenaren konparazio-erreferentzia. Bertako loopback sarean, presio-proba konkurrente berdin batean, etxeko garapeneko [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) zerbitzariaren eta `moonbitlang/core/async/http` ofizialaren errendimendua alderatzen dira.

Memoria-mailako mikroerreferentziak [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) direktorioan daude.

## Exekuzio-modua

Erreferentzia honek Native helburua baino ez du onartzen; zuzenean exekuta daiteke edo bildutako eskuizkribu baten bidez zama-ahalmenaren konparazioa ateratu:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Ebaluazio-probak

- `tcp_get_c1_300`: konexio iraunkor bakar batean `GET /health` eskaerak egiten jarraitzea
- `tcp_get_c16_1600`: konexio iraunkor konkurrente anitzekin `GET /health` eskaerak egitea
- `tcp_put128_c16_1600`: konexio iraunkor konkurrente anitzekin 128 byteko zama duten `PUT /echo` islapen-eskaerak bidaltzea
