# demo/app/gen

Paquet d'encaix per a la distribució de rutes RPC i la codificació/descodificació de paràmetres, generat automàticament per [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) per a l'aplicació d'exemple; no l'editeu manualment.

Recull totes les funcions asíncrones públiques de [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) i [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), i proporciona constants estables d'ID de funció numèriques, adaptadors de punts finals del servidor i funcions de muntatge amb un sol clic.

## Regenerar

Després de modificar les definicions d'interfície a `demo/app/api`, executeu el generador de codi per actualitzar aquest paquet i les declaracions del front-termina:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Interfícies exportades

- `mount(router, cfg?)`: munta les rutes `PUT /todo` i `PUT /probe` a `@srv.Router` i retorna el router
- `todo_service(cfg?)` / `probe_service(cfg?)`: construeixen, respectivament, les instàncies de `@core.RpcService` dels grups corresponents
- `TodoHandler` / `ProbeHandler`: tipus de distribuïdors estàtics que implementen `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: constants d'ID de funció de tipus `UInt32` per a cada procediment remot
