# demo/app/gen

Автоматично згенерований [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) пакет-прокладка для розподілу RPC-маршрутів і кодування/декодування параметрів прикладного застосунку. Не редагуйте вручну.

Збирає всі відкриті асинхронні функції з [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) та [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), надає стабільні константи з ID функцій, адаптери серверних точок і функцію кріплення одним кроком.

## Перегенерувати

Після зміни визначень інтерфейсів у `demo/app/api` запустіть генератор коду, щоб оновити цей пакет та оголошення для фронтенду:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Експортовані інтерфейси

- `mount(router, cfg?)`: прикріплює маршрути `PUT /todo` та `PUT /probe` до `@srv.Router` і повертає маршрутизатор
- `todo_service(cfg?)` / `probe_service(cfg?)`: створюють відповідні екземпляри `@core.RpcService` для кожної групи
- `TodoHandler` / `ProbeHandler`: статичні типи розподільників, що реалізують `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: константи з ID функцій типу `UInt32` для кожної віддаленої процедури
