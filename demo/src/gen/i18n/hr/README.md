# demo/app/gen

RPC paket za distribuciju ruta i enkodiranje/dekodiranje parametara koji je automatski generirao [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) za primjernu aplikaciju; nemojte ga ručno uređivati.

Objedinjuje sve javne asinkrone funkcije iz [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) i [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), pružajući stabilne numeričke konstante ID-ova funkcija, adaptere krajnjih točaka servera te funkciju za montažu jednim klikom.

## Ponovna generacija

Nakon izmjene definicija sučelja u `demo/app/api`, pokrenite generator koda za osvježavanje ovog paketa i frontend deklaracija:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Izvoz sučelja

- `mount(router, cfg?)`: montira rute `PUT /todo` i `PUT /probe` na `@srv.Router` te vraća ruter
- `todo_service(cfg?)` / `probe_service(cfg?)`: izrađuju instance `@core.RpcService` za odgovarajuće grupe
- `TodoHandler` / `ProbeHandler`: statičke distribucijske tipove koji implementiraju `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: konstante ID-ova funkcija tipa `UInt32` za svaki udaljeni postupak
