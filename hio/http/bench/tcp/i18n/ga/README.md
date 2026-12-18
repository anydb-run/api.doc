# http/bench/tcp

Bunlíne chomparáide ar tháirgiúlacht fhreastalaí TCP cúlchiorcaid HTTP/1.1, ag cur feidhmíocht taobh fhreastalaí [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ar fhorbair muid féin i gcomparáid le `moonbitlang/core/async/http` oifigiúil faoi theastas brú comhthráthach cúlchiorcaid an mheáin chéanna.

Féach [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) le haghaidh mionbhunlíne ar leibhéal na cuimhne.

## Modh rite

Ní thacaítear leis an mbunlíne seo ach don sprioc Native; is féidir í a rith go díreach nó an chomparáid táirgiúlachta a thaispeáint trí script chomhtháite:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Tionscadail mheastóireachta

- `tcp_get_c1_300`: iarratais leanúnacha `GET /health` trí cheangal buan aonair
- `tcp_get_c16_1600`: iarratais `GET /health` trí cheangail bhuana iomaíocha ilchónaigh
- `tcp_put128_c16_1600`: iarratais athfhillte `PUT /echo` le barrachas 128 bhiatáin a sheoladh trí cheangail bhuana iomaíocha ilchónaigh
