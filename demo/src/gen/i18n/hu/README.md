# demo/app/gen

A [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) által az mintaalkalmazáshoz automatikusan generált RPC-útvonal-elosztó és paraméter-kódoló/kódfejtő segédcsomag; kézi szerkesztés tilos.

Összegzi a [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) és a [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) összes nyilvános aszinkron függvényét, és stabil numerikus függvényazonosító-állandókat, szerveroldali illesztőprogramokat, valamint egy kattintással használható függvénybekötést biztosít.

## Újragenerálás

A `demo/app/api` alatti interfészdefiníciók módosítása után futtassa a kódgenerátort a jelen csomag és a front-end deklarációk frissítéséhez:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exportált interfész

- `mount(router, cfg?)`: a `PUT /todo` és a `PUT /probe` útvonalakat a `@srv.Router` alaphoz rendeli, majd visszaadja az útvonalkezelőt
- `todo_service(cfg?)` / `probe_service(cfg?)`: külön-külön létrehozza az adott csoporthoz tartozó `@core.RpcService` példányokat
- `TodoHandler` / `ProbeHandler`: az `@core.RpcHandler` statikus elosztó típusainak megvalósítása
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: az egyes távoli eljárásokhoz tartozó `UInt32` függvényazonosító-állandók
