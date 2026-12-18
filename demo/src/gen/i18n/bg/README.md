# demo/app/gen

Пакет за RPC маршрутизация и сериализация/десериализация на параметри, автоматично генериран от [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) за демонстрационното приложение. Не го редактирайте ръчно.

Обединява всички публични асинхронни функции от [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) и [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), като предоставя стабилни константи за числови ID на функции, адаптери за сървърни крайни точки и функция за монтиране с един клик.

## Прегенериране

След промяна на дефинициите на интерфейсите в `demo/app/api`, стартирайте генератора на код, за да актуализирате този пакет и декларациите на фронтенда:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Експортирани интерфейси

- `mount(router, cfg?)`: Монтира маршрутите `PUT /todo` и `PUT /probe` към `@srv.Router` и връща рутера
- `todo_service(cfg?)` / `probe_service(cfg?)`: Създават съответни екземпляри на `@core.RpcService` за всяка група
- `TodoHandler` / `ProbeHandler`: Статични типове дистрибутори, реализиращи `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Константи от тип `UInt32` – ID на функциите за съответните отдалечени процедури
