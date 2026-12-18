# http/bench/tcp

HTTP/1.1-kiertoliitännän TCP-palvelimen läpäisykyvyn vertailutesti: samassa paikallisessa kiertoliitännän samanaikaisessa kuormitustestissä vertaa itsekehitetyn [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ja virallisen `moonbitlang/core/async/http` palvelimen suorituskyvyn.

Muistitason mikrotestit löytyvät osoitteesta [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Käynnistystapa

Tämä vertailutesti tukee ainoastaan Native-kohteen suorittamista. Sen voi ajaa suoraan tai käyttää koosteohjelmaa läpäisykykyjen vertailun tuottamiseen:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testit

- `tcp_get_c1_300`: yhden pysyvän yhteyden jatkuvat `GET /health`-pyynnöt
- `tcp_get_c16_1600`: useiden samanaikaisten pysyvien yhteyksien `GET /health`-pyynnöt
- `tcp_put128_c16_1600`: useiden samanaikaisten pysyvien yhteyksien 128 tavun kuormaa sisältävät `PUT /echo`-kaikupyyntöjä
