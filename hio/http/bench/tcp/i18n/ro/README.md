# http/bench/tcp

Test de referință comparativ al debitului serverului TCP de buclă internă HTTP/1.1, comparând performanța serverului personalizat [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) cu cea a serverului oficial `moonbitlang/core/async/http` în condiții de stres concurent pe bucla internă a aceluiași sistem.

Testul de referință mic la nivel de memorie este disponibil în [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Mod de rulare

Acest test de referință suportă doar ținta Native și poate fi rulat direct sau prin intermediul unui script de agregare pentru a genera o comparație a debitului:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Proiecte evaluate

- `tcp_get_c1_300`: solicitări continue `GET /health` printr-o singură conexiune persistentă
- `tcp_get_c16_1600`: solicitări `GET /health` prin mai multe conexiuni persistente concurente
- `tcp_put128_c16_1600`: solicitări de ecou `PUT /echo` cu o sarcină utilă de 128 de octeți, transmise prin mai multe conexiuni persistente concurente
