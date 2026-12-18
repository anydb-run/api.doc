# demo/app/gen

Automatiškai sukurta pavyzdinei programai skirta RPC maršrutų paskirstymo ir parametrų kodavimo/dekodavimo jungiamoji biblioteka, generuojama naudojant [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen). Rankiniu būdu nekeiskite.

Apibendrina visas viešas asinchronines funkcijas iš [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ir [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), teikdama stabilias skaitmenines funkcijų ID konstantas, serverio galinių taškų adapterius bei vieno veiksmo prijungimo funkciją.

## Regeneruoti

Pakeitę sąsajos apibrėžimus kataloge `demo/app/api`, paleiskite kodo generatorių, kad atnaujintumėte šią biblioteką ir frontendo deklaracijas:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eksportuojama sąsaja

- `mount(router, cfg?)`: prijungia maršrutus `PUT /todo` ir `PUT /probe` prie `@srv.Router` ir grąžina maršrutizatorių
- `todo_service(cfg?)` / `probe_service(cfg?)`: atitinkamai sukuria atitinkamos grupės `@core.RpcService` egzempliorių
- `TodoHandler` / `ProbeHandler`: statinio paskirstymo tipo klasės, įgyvendinančios `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: kiekvienam nuotoliniam procesui priskirtos `UInt32` funkcijos ID konstantos
