# http/bench

Osnovne komponente protokola HTTP, cevovodi vmesne programske opreme in mikronadzorni nabor za storitve HTTP/1.1 s cevovodnim načinom, ki meri čas za analizo zahtevkovnih glav, razpršitev poti in obdelavo povezav prek pomnilniških cevovodov.

Obsega [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) in [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); primerjavo z resničnim povratnim TCP-jem najdete v [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Način izvajanja

Izvedite mikronadzor HTTP-ja na ravni pomnilnika v okolju Native ali Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Z eno ukazom izvedite mikronadzore Native in Wasm-GC ter primerjalni test s povratnim TCP-jem:

```bash
bun ./http/bench/script/run.js
```

## Meritve

- `headers_get_set_64`: neobčutljive poiskave, nastavitve in brisanja v `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` izloči določeno polje iz zahtevkovne glave `Cookie` z več ključi in vrednostmi
- `router_mw_put_16`: razpršitev poti za zahtevek `PUT` prek steka vmesne programske opreme `Router`, ki vključuje `Cors`, `RealIp` in `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: obdelava cevovodnih zahtevkov HTTP/1.1 `GET` in `PUT` prek `@h1.serve_conn` v pomnilniškem cevovodu
