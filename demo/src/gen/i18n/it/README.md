# demo/app/gen

Pacchetto di colla per la distribuzione dei routing RPC e la codifica/decodifica dei parametri, generato automaticamente da [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) per l'applicazione di esempio. Non modificarlo manualmente.

Riassume tutte le funzioni asincrone pubbliche in [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) e [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), fornendo costanti stabili per gli ID numerici delle funzioni, adattatori per gli endpoint server e funzioni di montaggio con un solo comando.

## Rigenerazione

Dopo aver modificato le definizioni delle interfacce in `demo/app/api`, eseguire il generatore di codice per aggiornare questo pacchetto e le dichiarazioni del frontend:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Esportazione delle interfacce

- `mount(router, cfg?)`: monta i routing `PUT /todo` e `PUT /probe` su `@srv.Router` e restituisce il router
- `todo_service(cfg?)` / `probe_service(cfg?)`: costruisce rispettivamente le istanze di `@core.RpcService` per i gruppi corrispondenti
- `TodoHandler` / `ProbeHandler`: tipi di distributore statico che implementa `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: costanti `UInt32` degli ID delle funzioni corrispondenti a ciascuna procedura remota
