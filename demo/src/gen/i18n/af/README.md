# demo/app/gen

Otogegenereerde RPC-roetesverspreidings- en parameterkodeer/-ontkoderingsplakpakket deur [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) vir die voorbeeldtoepassing; moenie handmatig wysig nie.

Bundel al die openbare asinsinkrone funksies in [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) en [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) saam en verskaf stabiele numeriese funksie-ID-konstantes, dienspuntadaptere en eenklik-koppel-funksies.

## Hergegenereer

Wysig die koppelvlakdefinisies onder `demo/app/api` en voer dan die kodegenerator uit om hierdie pakket en die front-end-verklarings op te dateer:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Koppelvlakke

- `mount(router, cfg?)`: Koppel die `PUT /todo`- en `PUT /probe`-roetes aan `@srv.Router` en gee die roete terug
- `todo_service(cfg?)` / `probe_service(cfg?)`: Skep onderskeidelik die ooreenstemmende `@core.RpcService`-instansie vir die betrokke groep
- `TodoHandler` / `ProbeHandler`: Statische verspreidertipes wat `@core.RpcHandler` implementeer
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-funksie-ID-konstantes vir elke betrokke afgeleë proses
