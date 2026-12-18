# http/bench/tcp

HTTP/1.1 бенчмарк за упоређивање пропусног опсега TCP сервера на локалној петљи; у истовременом оптерећењу на локалној петљи упоређују се перформансе сопственог [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) и званичног `moonbitlang/core/async/http` сервера.

Микро-бенчмарк нивоа меморије погледајте у [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Најн покретања

Овај бенчмарк подржава само циљ Native и може се покренути директно или преко скрипте за сабирање да би се добило упоређење пропусног опсега:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Тестиране сценарије

- `tcp_get_c1_300`: узастопни захтеви `GET /health` преко једне трајне везе
- `tcp_get_c16_1600`: захтеви `GET /health` преко више истовремених трајних веза
- `tcp_put128_c16_1600`: ехо-захтеви `PUT /echo` са оптерећењем од 128 бајтова преко више истовремених трајних веза
