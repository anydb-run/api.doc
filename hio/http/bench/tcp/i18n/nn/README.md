# http/bench/tcp

Samanlikningstest for gjennomstrøyming hos HTTP/1.1 TCP-tenarar over lokalring: under same samtidige belastningstest over lokalring på same maskin, samanliknar vi tenarprestasjonen til den eigenutvikla [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) med den offisielle `moonbitlang/core/async/http`.

For mikrotestar på minnenivå, sjå [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Korleis å køyre

Denne teststokken støttar berre Native-mål. Han kan køyrast direkte eller via eit samandragsskript som skriv ut ei gjennomstrøymingssamanlikning:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testelement

- `tcp_get_c1_300`: éin vedvarande tilkopling sender kontinuerlege `GET /health`-forespurnader
- `tcp_get_c16_1600`: fleire samtidige vedvarande tilkoplingar sender `GET /health`-forespurnader
- `tcp_put128_c16_1600`: fleire samtidige vedvarande tilkoplingar sender `PUT /echo`-tilbakemeldingsforespurnader med ein last på 128 byte
