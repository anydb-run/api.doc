# demo/app/gen

Et RPC-routefordelings- og parameterkodnings-/dekodningsgluebibliotek, der automatisk genereres af [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) til eksempelapplikationen. Undlad at redigere manuelt.

Samler alle offentlige asynkrone funktioner i [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) og [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) og tilbyder stabile numeriske konstanter for funktions-ID'er, serverendpoints-adaptere samt én-klik-montagefunktion.

## Regenerer

Efter at have ændret grænsefladedefinitionerne under `demo/app/api`, kør kodegeneratoren for at opdatere dette bibliotek og frontend-deklarationerne:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eksporterede grænseflader

- `mount(router, cfg?)`: Monter ruterne `PUT /todo` og `PUT /probe` på `@srv.Router` og returnerer routeren
- `todo_service(cfg?)` / `probe_service(cfg?)`: Konstruerer henholdsvis `@core.RpcService`-instanser for de tilhørende grupper
- `TodoHandler` / `ProbeHandler`: Statiske fordelingstyper, der implementerer `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-konstanter for funktions-ID'er, der svarer til hver fjernprocedure
