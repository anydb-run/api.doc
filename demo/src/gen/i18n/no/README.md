# demo/app/gen

En automatisk generert RPC-ruterfordelings- og parameterkoding-/dekodingspakke for eksempeleverktøyet, laget av [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen). Ikke rediger denne manuelt.

Samler alle offentlige asynkrone funksjoner i [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) og [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), og tilbyr stabile tallkonstanter for funksjons-ID-er, tjenestepunktadaptere og én-klikks monteringsfunksjoner.

## Regenerer

Etter at grensesnittdefinisjonene under `demo/app/api` er endret, kjør kodegeneratoren for å oppdatere denne pakken og frontend-deklarasjonene:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eksporterte grensesnitt

- `mount(router, cfg?)`: Monterer rutene `PUT /todo` og `PUT /probe` på `@srv.Router` og returnerer ruterobjektet
- `todo_service(cfg?)` / `probe_service(cfg?)`: Konstruerer henholdsvis `@core.RpcService`-instanser for de tilhørende gruppene
- `TodoHandler` / `ProbeHandler`: Typer for statisk distributør som implementerer `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-konstanter for funksjons-ID-ene til hver fjernprosedyre
