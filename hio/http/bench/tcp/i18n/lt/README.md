# http/bench/tcp

HTTP/1.1 kilpinio TCP serverio našumo palyginimo bazinis testas – toje pačioje vietinėje kilpinėje lygiagrečioje apkrovos aplinkoje palyginamas nuosavybinio [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ir oficialaus `moonbitlang/core/async/http` serverių našumas.

Atminties lygio mikrobazinių testų žr. [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Paleidimo būdas

Šis bazinis testas palaiko tik Native tikslinę platformą; jį galima paleisti tiesiogiai arba per apibendrinimo scenarijų gauti našumo palyginimo rezultatus:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Vertinami projektai

- `tcp_get_c1_300`: vieno nuolatinio ryšio nuoseklūs `GET /health` užklausimai
- `tcp_get_c16_1600`: kelių lygiagrečių nuolatinių ryšių `GET /health` užklausimai
- `tcp_put128_c16_1600`: kelių lygiagrečių nuolatinių ryšių `PUT /echo` atgarsio užklausimai, siunčiant 128 baitų naudingąją apkrovą
