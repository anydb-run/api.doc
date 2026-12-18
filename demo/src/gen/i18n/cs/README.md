# demo/app/gen

Balíček lepidla pro distribuci RPC tras a kódování/dekódování parametrů, automaticky vygenerovaný nástrojem [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) pro ukázkovou aplikaci. Neměňte ručně.

Shromažďuje všechny veřejné asynchronní funkce z [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) a [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) a poskytuje stabilní číselné konstanty ID funkcí, adaptéry koncových bodů služeb a funkce pro připojení jedním krokem.

## Přegenerování

Po úpravě definic rozhraní v `demo/app/api` spusťte generátor kódu pro obnovení tohoto balíčku a deklarací frontendu:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exportovaná rozhraní

- `mount(router, cfg?)`: Připojí trasy `PUT /todo` a `PUT /probe` do `@srv.Router` a vrátí router
- `todo_service(cfg?)` / `probe_service(cfg?)`: Vytvoří instance `@core.RpcService` pro příslušné skupiny
- `TodoHandler` / `ProbeHandler`: Statické typy dispečerů implementující `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Konstanty `UInt32` ID funkcí odpovídající jednotlivým vzdáleným procedurám
