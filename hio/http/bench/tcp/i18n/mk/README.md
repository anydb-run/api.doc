# http/bench/tcp

Базно споредување на протокот на HTTP/1.1 loopback TCP сервер: при иста локална loopback конкурентна оптоварувачка тест, се споредуваат перформансите на сопствениот [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) и официјалниот `moonbitlang/core/async/http` сервер.

Микро-базни тестови на ниво на меморија се наоѓаат во [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Начин на извршување

Овој базен тест поддржува само Native цел и може да се изврши директно или преку скрипта за обединување за да се прикаже споредбата на протокот:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Предмети на оценување

- `tcp_get_c1_300`: непрекинати барања `GET /health` преку една трајна врска
- `tcp_get_c16_1600`: барања `GET /health` преку повеќе паралелни трајни врски
- `tcp_put128_c16_1600`: испраќање `PUT /echo` барања за одраз со корисен товар од 128 бајти преку повеќе паралелни трајни врски
