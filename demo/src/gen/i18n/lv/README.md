# demo/app/gen

Automātiski ar [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ģenerēta RPC maršrutu izsaukumu sadalīšanas un parametru kodēšanas/dekodēšanas sasaistes pakotne parauglietojumprogrammai; lūdzu, nerediģējiet to manuāli.

Apkopj visas publiskās asinhronās funkcijas no [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) un [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), nodrošinot stabilas skaitliskas funkciju ID konstantes, servera galapunktu adapterus un viena izsaukuma pieslēgšanas funkciju.

## Atkārtota ģenerēšana

Pēc saskarņu definīciju izmaiņām `demo/app/api` palaidiet koda ģeneratoru, lai atjauninātu šo pakotni un klientpuses deklarācijas:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eksportētās saskarnes

- `mount(router, cfg?)`: pieslēdz maršrutus `PUT /todo` un `PUT /probe` maršrutētājam `@srv.Router` un atgriež maršrutētāju
- `todo_service(cfg?)` / `probe_service(cfg?)`: attiecīgi izveido atbilstošo grupu `@core.RpcService` eksemplārus
- `TodoHandler` / `ProbeHandler`: statiskie dispečeru tipi, kas īsteno `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: katrai attālinātajai procedūrai atbilstošās `UInt32` funkcijas ID konstantes
