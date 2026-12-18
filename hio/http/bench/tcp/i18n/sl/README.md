# http/bench/tcp

Primerjalna meritev prepustnosti HTTP/1.1 TCP-strežnika na povratni zanki; ob sočasnem obremenjevanju prek lokalne povratne zanke primerjamo zmogljivost lastnega [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) in uradnega strežnika `moonbitlang/core/async/http`.

Memorijske mikromeritve so na voljo v [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Način izvajanja

Ta meritev podpira le cilj Native; jo lahko izvedete neposredno ali prek zbirnega skripta za prikaz primerjave prepustnosti:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Merilne postavke

- `tcp_get_c1_300`: zaporedne zahteve `GET /health` prek ene trajne povezave
- `tcp_get_c16_1600`: zahteve `GET /health` prek več sočasnih trajnih povezav
- `tcp_put128_c16_1600`: odzivne zahteve `PUT /echo` s 128-bajtnimi podatki prek več sočasnih trajnih povezav
