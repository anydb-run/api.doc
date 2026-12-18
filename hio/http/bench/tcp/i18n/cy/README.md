# http/bench/tcp

Benchmark cymharu trwythiant gweinydd TCP cylchdroi HTTP/1.1, sy'n cymharu perfformiad y gweinydd [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) a ddatblygwyd yn fewnol â `moonbitlang/core/async/http` swyddogol, o dan brofion pwysau cydamserol ar y cylchdroi lleol yr un fath.

Gweler [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) am ficro-benchmarkau lefel cof.

## Ffordd o redeg

Mae'r benchmark hwn yn cefnogi'r targed Native yn unig; gellir ei redeg yn uniongyrchol neu ddefnyddio sgript casglu i allbynnu'r cymhariaeth trwythiant:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Eitemau'r asesiad

- `tcp_get_c1_300`: Gofynion `GET /health` dilynol dros un cysylltiad parhaol
- `tcp_get_c16_1600`: Gofynion `GET /health` dros sawl cysylltiad parhaol mewn cydamser
- `tcp_put128_c16_1600`: Gofynion adlewyrchu `PUT /echo` dros sawl cysylltiad parhaol mewn cydamser, gan anfon llwyth o 128 bait
