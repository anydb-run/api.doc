# http/bench/tcp

HTTP/1.1 loopback TCP-сервер үткәрүчәнлек чагыштыру эталоны; шул ук локаль loopback бәйләнештә берьюлы йөкләү сынавында үз эшләнгән [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) һәм рәсми `moonbitlang/core/async/http` сервер җитештерүчәнлеген чагыштыру.

Хәтер дәрәҗәсендәге микроэталонны [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) карагыз.

## Эшләтү ысулы

Бу эталон Native максатын гына хуплый; аны турыдан-туры эшләтергә яки гомумиләштерү скрипты аша үткәрүчәнлек чагыштыруын чыгарырга мөмкин:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Бәяләү проектлары

- `tcp_get_c1_300`：бер сакланган бәйләнеш аша `GET /health` соравын өзлексез җибәрү
- `tcp_get_c16_1600`：берничә параллель сакланган бәйләнеш аша `GET /health` соравын җибәрү
- `tcp_put128_c16_1600`：берничә параллель сакланган бәйләнеш аша 128 байт йөк белән `PUT /echo` яңгырату соравын җибәрү
