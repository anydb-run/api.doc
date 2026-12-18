# demo/app/gen

Isang awtomatikong binuong RPC routing dispatch at parameter codec glue package para sa sample application gamit ang [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen); huwag itong baguhin nang mano-mano。

Pinagsasama ang lahat ng pampublikong asynchronous function mula sa [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) at [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), na naglalaman ng matatag na numeric function ID constants, server endpoint adapters, at one-click mount function。

## Muling Buuin

Pagkatapos baguhin ang mga interface definition sa ilalim ng `demo/app/api`, patakbuhin ang code generator upang i-refresh ang package na ito at ang mga frontend declaration：

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exported Interface

- `mount(router, cfg?)`：Ina-mount ang mga route na `PUT /todo` at `PUT /probe` sa `@srv.Router` at binabalik ang router
- `todo_service(cfg?)` / `probe_service(cfg?)`：Bumubuo ng kaukulang `@core.RpcService` instance para sa bawat grupo
- `TodoHandler` / `ProbeHandler`：Mga static dispatcher type na nag-i-implement ng `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`：Mga `UInt32` function ID constant na kumakatawan sa bawat remote procedure
