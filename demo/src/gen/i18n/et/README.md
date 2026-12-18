# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) poolt näidise rakenduse jaoks automaatselt genereeritud RPC-ruuteri jaotuse ja parameetrite kodeerimise/dekodeerimise abipakett, ärge muutke seda käsitsi.

Kogub kokku kõik avalikud asünkroonsed funktsioonid [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ja [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) kataloogidest ning pakub stabiilseid numbralisi funktsiooni-ID konstante, serveriotsapunkti adaptereid ja üheklõpsuga kinnitamise funktsioone.

## Regeneeri

Pärast `demo/app/api` all olevate liidesemääratluste muutmist käivitage koodigeneraator, et värskendada seda paketti ja frontendi deklaratsioone:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Ekspordi liidesed

- `mount(router, cfg?)`: kinnitab ruuterid `PUT /todo` ja `PUT /probe` objektile `@srv.Router` ning tagastab ruuteri
- `todo_service(cfg?)` / `probe_service(cfg?)`: loovad vastavalt oma rühma `@core.RpcService` instantsi
- `TodoHandler` / `ProbeHandler`: staatilised jaotustüübid, mis rakendavad `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: iga kaugmenetlusele vastavad `UInt32` funktsiooni-ID konstandid
