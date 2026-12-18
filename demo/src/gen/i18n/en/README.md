# demo/app/gen

Auto-generated RPC route dispatch and parameter codec glue package for the demo app, produced by [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen). Do not edit manually.

Aggregates all public async functions from [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) and [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), providing stable numeric function ID constants, server endpoint adapters, and a one-shot mount function.

## Regenerate

After modifying the interface definitions under `demo/app/api`, run the code generator to refresh this package and the front-end declarations:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exported Interfaces

- `mount(router, cfg?)`: mounts the `PUT /todo` and `PUT /probe` routes onto `@srv.Router` and returns the router
- `todo_service(cfg?)` / `probe_service(cfg?)`: constructs an `@core.RpcService` instance for the corresponding group
- `TodoHandler` / `ProbeHandler`: static dispatcher types implementing `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32` function ID constants for each remote procedure
