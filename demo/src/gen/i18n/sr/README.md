# demo/app/gen

Pomoćni paket za distribuciju RPC ruta i enkodovanje/dekodovanje parametara, automatski generisan od strane [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) za primer aplikacije; nemojte ručno menjati.

Objedinjuje sve javne asinhrone funkcije iz [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) i [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), pružajući stabilne numeričke konstante ID-ova funkcija, adaptere krajnjih tačaka na serveru i funkcije za montažu jednim klikom.

## Ponovna generacija

Nakon izmene definicija interfejsa u `demo/app/api`, pokrenite generator koda da ažurira ovaj paket i deklaracije na front-endu:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Izvoz interfejsa

- `mount(router, cfg?)`: montira rute `PUT /todo` i `PUT /probe` na `@srv.Router` i vraća rutera
- `todo_service(cfg?)` / `probe_service(cfg?)`: konstruišu instance `@core.RpcService` za odgovarajuće grupe
- `TodoHandler` / `ProbeHandler`: statički distributerni tipovi koji implementiraju `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: konstante `UInt32` ID-ova funkcija za svaku udaljenu proceduru
