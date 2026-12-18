# http/bench/tcp

HTTP/1.1 loopback TCP szerverek átviteli sebességének összehasonlító benchmarkja: ugyanazon a helyi loopback kapcsolaton végzett egyidejű terhelés mellett hasonlítja össze a saját fejlesztésű [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) és a hivatalos `moonbitlang/core/async/http` szerverek teljesítményét.

A memóriaszintű mikrobenchmarkokat lásd itt: [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Működtetés

Ez a benchmark kizárólag a Native célplatformot támogatja; közvetlenül futtatható, vagy az összesítő szkript segítségével kiíratható az átviteli sebességek összehasonlítása:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Tesztfeladatok

- `tcp_get_c1_300`: egyetlen tartós kapcsolat sorozatos `GET /health` kérései
- `tcp_get_c16_1600`: több párhazamos, tartós kapcsolat által indított `GET /health` kérések
- `tcp_put128_c16_1600`: több párhazamos, tartós kapcsolat által indított, 128 bájtos terheletű `PUT /echo` visszajátszási kérések
