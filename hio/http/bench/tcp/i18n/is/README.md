# http/bench/tcp

Mælikvarði fyrir samanburð á umferðargetu HTTP/1.1 hringlástráðs-TCP-þjóna: borinn saman við eigin [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) og formlega `moonbitlang/core/async/http` þjóna á þjónustuhlið undir sömu samþrjótandi álagsprófun yfir staðbundna hringrás.

Smáumælikvarði á minnisstigi finnst í [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Keyrsleið

Þessi mælikvarði styður aðeins Native-markmið og má keyra beint eða útgefa samanburð á umferðargetu með samantektarskriftu:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Mælistig

- `tcp_get_c1_300`: samfelldar `GET /health`-beiðnir yfir eina varanlega tengingu
- `tcp_get_c16_1600`: samþrjótandi `GET /health`-beiðnir yfir margar varanlegar tengingar
- `tcp_put128_c16_1600`: samþrjótandi `PUT /echo`-endursýningsbeiðnir yfir margar varanlegar tengingar með 128 bíta álagsbörum
