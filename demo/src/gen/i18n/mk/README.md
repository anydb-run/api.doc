# demo/app/gen

Овој пакет за RPC-рутирање и серијализација/десеријализација на параметри е автоматски генериран од [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) за примерната апликација; не го уредувајте рачно.

Ја агрегира сите јавни асинхрони функции од [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) и [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), обезбедувајќи константи со стабилни нумерички ID-ја на функции, адаптери за серверски крајни точки и функција за монтирање со еден клик.

## Повторно генерирање

По измената на дефинициите на интерфејсите во `demo/app/api`, извршете го генераторот на код за да го ажурирате овој пакет и декларациите на frontend-от:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Извезување на интерфејсите

- `mount(router, cfg?)`: ги монтира рутите `PUT /todo` и `PUT /probe` на `@srv.Router` и го враќа рутерот
- `todo_service(cfg?)` / `probe_service(cfg?)`: конструираат инстанци на `@core.RpcService` за секоја соодветна група
- `TodoHandler` / `ProbeHandler`: статички дистрибутерски типови кои го имплементираат `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: константи од типот `UInt32` со ID-ја на функции за секоја далечна процедура
