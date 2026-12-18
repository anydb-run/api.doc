# http/bench

HTTP-protokollan peruskomponenttien, välityspalvelinputken ja HTTP/1.1-putkistopalvelun mikromittauskokoelma, joka mittaa pyyntöotsikoiden jäsennyksen, reititysjakelun ja muistiputken yhteyskäsitellyn kestot.

Kattaa moduulit [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ja [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); todellisen TCP-palautusyhteyden vertailu: [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Käyttötapa

Suorita muistitason HTTP-mikromittaukset Native- tai Wasm-GC-ympäristössä:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Suorita yhdellä komennolla Native- ja Wasm-GC-mikromittaukset sekä TCP-palautusyhteyden vertailutesti:

```bash
bun ./http/bench/script/run.js
```

## Mittauskohteet

- `headers_get_set_64`: `Headers`-rakenteen iso- ja pienikirjaimia erottamattomat haku-, asetus- ja poistotoiminnot
- `cookie_get_multi_64`: `@base.cookie_get` poimii halutun kentän useita avain–arvopareja sisältävästä `Cookie`-pyyntöotsikosta
- `router_mw_put_16`: `Router`-komponentin `PUT`-reititysjakelu `Cors`-, `RealIp`- ja `TraceLog`-välityspalvelinputken kautta
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` käsittelee muistiputkessa HTTP/1.1-putkistona siirtyviä `GET`- ja `PUT`-pyyntöjä
