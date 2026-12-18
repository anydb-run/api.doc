# demo/app/gen

Автоматически сгенерированный пакет-«клей» [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) для маршрутизации RPC и кодирования/декодирования параметров в демонстрационном приложении. Не редактируйте вручную.

Агрегирует все публичные асинхронные функции из [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) и [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), предоставляя стабильные числовые константы ID функций, адаптеры серверных точек и функцию монтирования в один клик.

## Пересоздание

После изменения определений интерфейсов в `demo/app/api` запустите генератор кода для обновления данного пакета и фронтенд-деклараций:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Экспортируемые интерфейсы

- `mount(router, cfg?)`: монтирует маршруты `PUT /todo` и `PUT /probe` в `@srv.Router` и возвращает маршрутизатор
- `todo_service(cfg?)` / `probe_service(cfg?)`: создают экземпляры `@core.RpcService` для соответствующих групп
- `TodoHandler` / `ProbeHandler`: статические типы-диспетчеры, реализующие `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: константы ID функций типа `UInt32` для каждого удалённого вызова
