# demo/app/gen

RPC-пакет для размеркавання маршрутаў і серыялізацыі/дэсэрыялізацыі параметраў, аўтаматычна згенераваны [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) для прыкладной праграмы; не рэдагуйце яго ўручную.

Аглядае ўсе публічныя асінкронныя функцыі ў [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) і [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), прапануе стабільныя лікавыя канстанты ідэнтыфікатараў функцый, адаптары серверных канцавых пунктаў і функцыю мацавання ў адзін клік.

## Паўторная генерацыя

Пасля змянення азначэнняў інтэрфейсаў у `demo/app/api` запусціце генератар кода, каб абнавіць гэты пакет і дэкларацыі фронтэнду:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Экспарт інтэрфейсаў

- `mount(router, cfg?)`: мацуе маршруты `PUT /todo` і `PUT /probe` да `@srv.Router` і вяртае маршрутызатар
- `todo_service(cfg?)` / `probe_service(cfg?)`: ствараюць асобнікі `@core.RpcService` для адпаведнай групы
- `TodoHandler` / `ProbeHandler`: статычныя тыпы размеркавальнікаў, якія рэалізуюць `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: канстанты ідэнтыфікатараў функцый `UInt32` для кожнай аддаленай працэдуры
