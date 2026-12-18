# demo/app/gen

Un pachet de legătură pentru distribuirea rutelor RPC și codarea/decodarea parametrilor, generat automat de [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) pentru aplicația de exemplu; nu îl editați manual.

Reunește toate funcțiile asincrone publice din [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) și [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), oferind constante stabile pentru ID-urile numerice ale funcțiilor, adaptoare pentru endpoint-uri de server și funcții de montare cu un singur clic.

## Regenerare

După modificarea definițiilor de interfață din `demo/app/api`, rulați generatorul de cod pentru a actualiza acest pachet și declarațiile frontend:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exportare interfețe

- `mount(router, cfg?)`: montează rutele `PUT /todo` și `PUT /probe` la `@srv.Router` și returnează routerul
- `todo_service(cfg?)` / `probe_service(cfg?)`: construiesc, respectiv, instanțe `@core.RpcService` pentru grupurile corespunzătoare
- `TodoHandler` / `ProbeHandler`: tipuri de distribuitori statici care implementează `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: constante `UInt32` pentru ID-urile funcțiilor corespunzătoare fiecărui apel de procedură la distanță
