# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) -paketilla esimerkkisovellukselle automaattisesti generoitu RPC-reitityksen jakelu- ja parametrien koodaus-/dekoodausliimapaketti. Älä muokkaa tätä manuaalisesti.

Koostaa kaikki julkiset asynkroniset funktiot osoitteista [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ja [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ja tarjoaa vakaita numeraalisia funktio-ID-vakioita, palvelinpäätepisteiden sovittimia sekä yhden avauksen kiinnitysfunctiot.

## Regeneroi

Kun olet muokannut kansion `demo/app/api` alla olevia rajapintamäärittelyitä, suorita koodigeneraattori päivittääksesi tämän paketin ja etukäytön määrittelyt:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Vietut rajapinnat

- `mount(router, cfg?)`: kiinnittää reitit `PUT /todo` ja `PUT /probe` kohteeseen `@srv.Router` ja palauttaa reitittimen
- `todo_service(cfg?)` / `probe_service(cfg?)`: luovat kunkin ryhmänsä `@core.RpcService`-instanssin
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`:n staattiset jakelintyypit
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: kunkin etämenettelyn vastaavat `UInt32`-funktio-ID-vakiot
