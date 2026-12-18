# http/bench/tcp

HTTP/1.1 lokālās cilpas TCP servera caurlaides spējas salīdzinājuma standarta tests: vienādos lokālās cilpas vienlaicīgās slodzes testēšanas apstākļos salīdzina pašu izstrādātā [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) un oficiālā `moonbitlang/core/async/http` servera veiktspēju.

Atmiņas līmeņa mikrostandarta testus skatīt [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Palaišanas veids

Šis standarta tests atbalsta tikai Native mērķi; to var palaist tieši vai izmantot apkopošanas skriptu, lai iegūtu caurlaides spējas salīdzinājumu:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testēšanas projekti

- `tcp_get_c1_300`: viena pastāvīgā savienojuma secīgi nosūtīti `GET /health` pieprasījumi
- `tcp_get_c16_1600`: vairāku vienlaicīgu pastāvīgo savienojumu `GET /health` pieprasījumi
- `tcp_put128_c16_1600`: vairāku vienlaicīgu pastāvīgo savienojumu `PUT /echo` atbalss pieprasījumi ar 128 baitu slodzi
