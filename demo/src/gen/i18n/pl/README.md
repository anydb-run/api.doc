# demo/app/gen

Pakiet pomocniczy do dystrybucji tras RPC oraz kodowania i dekodowania parametrów, automatycznie generowany przez [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) dla aplikacji przykładowej — nie edytować ręcznie.

Agreguje wszystkie publiczne funkcje asynchroniczne z [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) oraz [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), udostępniając stabilne stałe identyfikatorów funkcji numerycznych, adaptery punktów końcowych serwera oraz funkcję montowania jednym poleceniem.

## Regeneracja

Po modyfikacji definicji interfejsów w `demo/app/api` uruchom generator kodu, aby zaktualizować ten pakiet oraz deklaracje frontendowe:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eksportowane interfejsy

- `mount(router, cfg?)`: montuje trasy `PUT /todo` i `PUT /probe` do `@srv.Router` i zwraca router
- `todo_service(cfg?)` / `probe_service(cfg?)`: tworzą odpowiednio instancje `@core.RpcService` dla poszczególnych grup
- `TodoHandler` / `ProbeHandler`: statyczne typy dystrybutorów implementujące `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: stałe identyfikatorów funkcji typu `UInt32` odpowiadające poszczególnym zdalnym procedurom
