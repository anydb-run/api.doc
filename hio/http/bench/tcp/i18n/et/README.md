# http/bench/tcp

HTTP/1.1 loopbacki TCP-serveri läbilaskevõime võrdluse baastest: sama kohaliku loopback-ühenduse paralleelse koormustesti korral võrreldakse omatoodud [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ja ametliku `moonbitlang/core/async/http` serveri jõudlust.

Mälu taseme mikrobeatsmarkid vt [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Käivitamine

See baastest toetab ainult Native-sihtmärki ning seda saab käivitada otse või kasutada kokkuvõtva skripti abil läbilaskevõime võrdluse väljastamiseks:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Baastesti juhud

- `tcp_get_c1_300`: ühe püsiva ühenduse järjestikused `GET /health` päringud
- `tcp_get_c16_1600`: mitme paralleelse püsiva ühenduse `GET /health` päringud
- `tcp_put128_c16_1600`: mitme paralleelse püsiva ühenduse kaudu 128-baidse koormusega `PUT /echo` kajastuspäringud
