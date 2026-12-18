# http/bench/tcp

HTTP/1.1 omloop-TCP-bediener deurslagvermoë-vergelykingsbaselyn, onder dieselfde plaaslike omloop-gelyktydige lastoets, vergelyk die selfontwikkelde [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) met die amptelike `moonbitlang/core/async/http`-bediener se werkverrigting.

Vir geheuevlak-mikrobaselyne, sien [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Bedieningsmetode

Hierdie baselyn ondersteun slegs die Native-teiken en kan direk uitgevoer word, of die deurslagvermoë-vergelyking kan deur die opsommingsskrips gegenereer word:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Evaluasieprojekte

- `tcp_get_c1_300`: Een volgehoue verbinding wat aaneenlopende `GET /health`-versoekes stuur
- `tcp_get_c16_1600`: Meervoudige gelyktydige volgehoue verbindings wat `GET /health`-versoekes stuur
- `tcp_put128_c16_1600`: Meervoudige gelyktydige volgehoue verbindings wat `PUT /echo`-versoekes met 'n 128-byte lading stuur
