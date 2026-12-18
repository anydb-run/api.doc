# demo/app/gen

Door [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) automatisch gegenereerd plamuurpakket voor RPC-routeverdeling en parametercodering/-decodering van de voorbeeldapplicatie; niet handmatig bewerken.

Vat alle openbare asynchrone functies uit [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) en [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) samen en biedt stabiele numerieke functie-ID-constanten, serverendpuntadapters en montagfuncties.

## Opnieuw genereren

Na wijziging van de interface-definities onder `demo/app/api`, voert u de codegenerator uit om dit pakket en de front-end-declaraties bij te werken:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Geëxporteerde interface

- `mount(router, cfg?)`: monteert de routes `PUT /todo` en `PUT /probe` op `@srv.Router` en geeft de router terug
- `todo_service(cfg?)` / `probe_service(cfg?)`: construeert respectievelijk de `@core.RpcService`-instantie voor de bijbehorende groep
- `TodoHandler` / `ProbeHandler`: statische dispatcher-types die `@core.RpcHandler` implementeren
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-functie-ID-constanten voor elk remote procedureaanroep
