# demo/app/gen

RPC povezovalni paket za razporejanje poti in kodiranje/dekodiranje parametrov, ki ga je za zgledno aplikacijo samodejno ustvaril [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen); ne urejajte ga ročno.

Povzame vse javne asinhrone funkcije iz [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) in [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ter zagotavlja stabilne številčne konstante ID-jev funkcij, posrednike končnih točk strežnika in funkcijo za namestitev s samodejnim klicem.

## Ponovna generacija

Po spremembi definicij vmesnikov v `demo/app/api` zaženite generator kode, da osvežite ta paket in izjave za odjemalca:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Izvoz vmesnikov

- `mount(router, cfg?)`: namesti poti `PUT /todo` in `PUT /probe` na `@srv.Router` ter vrne usmerjevalnik
- `todo_service(cfg?)` / `probe_service(cfg?)`: ustvarita instanci `@core.RpcService` za ustrezena skupini
- `TodoHandler` / `ProbeHandler`: statična tipa razporejevalnika, ki implementirata `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: številčne konstante ID-jev funkcij tipa `UInt32` za posamezne oddaljene postopke
