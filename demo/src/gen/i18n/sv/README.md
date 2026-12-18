# demo/app/gen

Ett kopplingspaket för RPC-routning, anropsdispatch samt kodning och avkodning av parametrar, som automatiskt genererats av [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) för exempelappen. Redigera inte manuellt.

Samlar alla offentliga asynkrona funktioner i [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) och [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) och tillhandahåller stabila konstanter för numeriska funktions-ID:n, serverändpunktsadaptrar samt en funktion för montering med ett klick.

## Generera om

När gränssnittsdefinitionerna under `demo/app/api` har ändrats kör du kodgeneratorn för att uppdatera detta paket och frontenddeklarationerna:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exporterat API

- `mount(router, cfg?)`: Monterar rutterna `PUT /todo` och `PUT /probe` på `@srv.Router` och returnerar routern
- `todo_service(cfg?)` / `probe_service(cfg?)`: Skapar varsin instans av `@core.RpcService` för respektive grupp
- `TodoHandler` / `ProbeHandler`: Statiska dispatchertyper som implementerar `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-konstanter med funktions-ID:n för respektive fjärrprocedur
