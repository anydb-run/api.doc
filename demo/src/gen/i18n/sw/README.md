# demo/app/gen

Kifurushi cha kuunganisha cha kugawa njia za RPC na kufungua na kufunga vigezo, kilichozalishwa kiotomatiki kwa programu ya mfano na [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen); usihariri kwa mkono.

Inajumuisha kazi zote za asynchronous zilizowekwa wazi katika [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) na [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ikitoa vigezo thabiti vya namba za ID za kazi, virekebishishaji vya ncha za huduma za seva, na kazi ya kuunganisha kwa ubofyo mmoja.

## Zalianisha upya

Baada ya kubadilisha ufafanuzi wa kiolesura chini ya `demo/app/api`, zindua jenereta ya msimbo ili kusasisha kifurushi hiki na maelezo ya upande wa mbele:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Kiolesura kilichotolewa

- `mount(router, cfg?)`: Huunganisha njia za `PUT /todo` na `PUT /probe` kwenye `@srv.Router` na kurudisha router
- `todo_service(cfg?)` / `probe_service(cfg?)`: Hujenga, mtawalia, mifano ya `@core.RpcService` ya kundi kila moja
- `TodoHandler` / `ProbeHandler`: Aina za mgawaji wa stetiki zinazotekeleza `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Vigezo vya `UInt32` vya ID za kazi kinacholingana na mchakato wa mbali kila moja
