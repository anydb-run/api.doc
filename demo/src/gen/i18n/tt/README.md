# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) тарафыннан үрнәк кушымта өчен автоматик рәвештә ясалган RPC маршрутларны тарату һәм параметрларны кодлау-декодлау ярыма пакеты; кулдан үзгәртмәгез.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) һәм [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) эчендәге барлык ачык асинхрон функцияләрне берләштерә; тотрыклы санлы функция ID константаларын, сервер очы адаптерларын һәм бер төймә белән тоташтыру функциясен тәкъдим итә.

## Яңадан ясау

`demo/app/api` астындагы интерфейс билгеләмәләрен үзгәрткәннән соң, бу пакетны һәм фронтенд белдерүләрен яңарту өчен код генераторын эшләтеп җибәрегез:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Интерфейсларны экспортлау

- `mount(router, cfg?)`: `PUT /todo` һәм `PUT /probe` маршрутларын `@srv.Router`-га тоташтыра һәм маршрутизаторны кайтара
- `todo_service(cfg?)` / `probe_service(cfg?)`: тиешле төркемнәр өчен `@core.RpcService` инстансларын аерым-аерым ясый
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` өчен статик таратучы типларны гамәлгә ашыра
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: һәр ерак процесска туры килгән `UInt32` функция ID константалары
