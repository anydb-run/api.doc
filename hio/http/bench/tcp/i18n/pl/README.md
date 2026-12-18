# http/bench/tcp

Porównawczy test przepustowości serwera TCP HTTP/1.1 na pętli zwrotnej – w ramach jednoczesnego testu obciążeniowego na tej samej maszynie lokalnej porównano wydajność własnego [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) z oficjalnym serwerem `moonbitlang/core/async/http`.

Mikrotesty na poziomie pamięci dostępne w [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Sposób uruchamiania

Niniejszy test obsługuje wyłącznie cel Native; można go uruchomić bezpośrednio lub za pomocą skryptu zbiorczego wygenerować porównanie przepustowości:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testowane przypadki

- `tcp_get_c1_300`: pojedyncze trwałe połączenie wykonujące kolejne zapytania `GET /health`
- `tcp_get_c16_1600`: wiele równoległych trwałych połączeń wykonujących zapytania `GET /health`
- `tcp_put128_c16_1600`: wiele równoległych trwałych połączeń wysyłających zapytania echo `PUT /echo` z danymi 128-bajtowymi
