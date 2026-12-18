# demo/app/gen

RPC-rutingfordelings- og parameterkodingspakke som er automatisk generert av [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) for ei demosøknad. Ikkje endra manuelt.

Sammar alle offentlege asynkrone funksjonar i [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) og [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), og gjer tilgjengelege stabile numeriske funksjons-ID-konstantar, tenestepunktadapterar og monteringsfunksjon med eitt klikk.

## Regenerer

Etter endringar av grensesnittdefinisjonane under `demo/app/api`, køyr kodegeneratoren for å oppdatere denne pakka og frontend-deklarasjonane:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eksporterte grensesnitt

- `mount(router, cfg?)`: Monter routingane `PUT /todo` og `PUT /probe` på `@srv.Router` og returnerer ruteren
- `todo_service(cfg?)` / `probe_service(cfg?)`: Konstruerer høvesvis instansar av `@core.RpcService` for kvar sin gruppe
- `TodoHandler` / `ProbeHandler`: Statiske distributørtypar som implementerer `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-funksjons-ID-konstantar for kvart fjernprosedyre
