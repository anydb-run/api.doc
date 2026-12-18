# demo/app/gen

Pecyn glw a gynhyrchwyd yn awtomatig gan [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ar gyfer y gweithrediad enghraifft, ar gyfer dosbarthu fforddau RPC a chodi/dadgodi paramedrau; peidiwch â'i olygu â llaw.

Casglu pob ffwythiant asyncron cyhoeddus o [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) a [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), gan ddarparu cysonion ID ffwythiant digidol sefydlog, addaswyr terfynell gweinyddol a ffwythiant mowntio ag un clym.

## Ail-gynhyrchu

Ar ôl newid y diffiniadau rhyngwyneb o dan `demo/app/api`, rhedwch y cynhyrchydd cod i ddiweddaru'r pecyn hwn a'r datganiadau blaenol:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Rhyngwynebau esgyn

- `mount(router, cfg?)`: Mowntio'r fforddau `PUT /todo` a `PUT /probe` i `@srv.Router` a dychwelyd y router
- `todo_service(cfg?)` / `probe_service(cfg?)`: Adeiladu enghreifftiau o `@core.RpcService` ar gyfer pob grŵp yn y drefn honno
- `TodoHandler` / `ProbeHandler`: Mathau dosbarthu sefydlog sy'n gweithredu `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Cysonion ID ffwythiant `UInt32` sy'n cyfategu i bob broses bell
