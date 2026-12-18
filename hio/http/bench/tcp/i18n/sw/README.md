# http/bench/tcp

Kipimo cha kulinganisha utiririshaji wa seva ya TCP ya kurejea ndani ya HTTP/1.1: hulinganisha utendaji wa seva ya [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) iliyotengenezwa wenyewe na ya rasmi ya `moonbitlang/core/async/http` chini ya majaribio ya usukuma wa kimwendo kwenye kurejea ndani ya kompyuta hiyo hiyo.

Kwa vipimo vidogo vya kiwango cha kumbukumbu, tazama [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Jinsi ya Kuendesha

Kipimo hiki kinatia lengo la Native pekee; linaweza kuendeshwa moja kwa moja au kupitia skripti ya muhtasari ili kutoa mlinganisho wa utiririshaji:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Vipimo Vilivyohusishwa

- `tcp_get_c1_300`: Uingilio mmoja unaodumu unaofanya maombi ya mfululizo ya `GET /health`
- `tcp_get_c16_1600`: Viungo vingi vya kimwendo vinavyodumu vinavyofanya maombi ya `GET /health`
- `tcp_put128_c16_1600`: Viungo vingi vya kimwendo vinavyodumu vinavyotuma maombi ya `PUT /echo` ya kurudia yenye mzigo wa baiti 128
