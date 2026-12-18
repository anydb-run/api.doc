# demo/app/gen

Von [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) automatisch generiertes Glue-Paket für RPC-Router-Dispatching und Parameter-Kodierung/-Dekodierung der Beispielanwendung – nicht manuell bearbeiten.

Fasst alle öffentlichen asynchronen Funktionen aus [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) und [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) zusammen und stellt stabile numerische Funktions-ID-Konstanten, Server-Endpunkt-Adapter sowie eine Ein-Klick-Mount-Funktion bereit.

## Neu generieren

Nach Änderungen an den Schnittstellendefinitionen unter `demo/app/api` den Code-Generator ausführen, um dieses Paket und die Frontend-Deklarationen zu aktualisieren:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Exportierte Schnittstellen

- `mount(router, cfg?)`: Mountet die Routen `PUT /todo` und `PUT /probe` auf `@srv.Router` und gibt den Router zurück
- `todo_service(cfg?)` / `probe_service(cfg?)`: Erzeugt jeweils eine `@core.RpcService`-Instanz für die entsprechende Gruppe
- `TodoHandler` / `ProbeHandler`: Statische Dispatcher-Typen, die `@core.RpcHandler` implementieren
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-Funktions-ID-Konstanten für die jeweiligen Remote-Prozesse
