# http/bench/tcp

HTTP/1.1 – usporedna referentna vrijednost protoka TCP poslužitelja na lokalnoj petlji; u istom lokalnom testu opterećenja s istodobnim zahtjevima na loopbacku uspoređuju se performanse vlastito razvijenog [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) i službenog `moonbitlang/core/async/http` poslužitelja.

Mikro-referentne testove na razini memorije pogledajte u [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Način pokretanja

Ova referentna vrijednost podržava samo ciljnu platformu Native te se može izravno pokrenuti ili putem skripte za objedinjavanje prikazati usporedba protoka:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testirani projekti

- `tcp_get_c1_300`: uzastopni zahtjevi `GET /health` preko jedne trajne veze
- `tcp_get_c16_1600`: zahtjevi `GET /health` preko više istodobnih trajnih veza
- `tcp_put128_c16_1600`: istodobni zahtjevi `PUT /echo` preko više trajnih veza, s korisnim podacima od 128 bajtova (echo)
