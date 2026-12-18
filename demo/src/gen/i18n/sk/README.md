# demo/app/gen

Prepojovací balík na distribúciu RPC trás a kódovanie/dekódovanie parametrov, automaticky vygenerovaný nástrojom [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) pre ukážkovú aplikáciu; neupravujte ho ručne.

Zhrnie všetky verejné asynchrónne funkcie z [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) a [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) a poskytne stabilné číselné konštanty ID funkcií, adaptéry serverových koncových bodov a funkcie na pripojenie jedným príkazom.

## Znovuvygenerovanie

Po úprave definícií rozhraní v priečinku `demo/app/api` spustite generátor kódu a tým obnovte tento balík aj deklarácie na strane klienta:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Export rozhraní

- `mount(router, cfg?)`: pripojí trasy `PUT /todo` a `PUT /probe` k `@srv.Router` a vráti router
- `todo_service(cfg?)` / `probe_service(cfg?)`: vytvoria príslušné inštancie `@core.RpcService` pre jednotlivé skupiny
- `TodoHandler` / `ProbeHandler`: statické typy distribútorov implementujúce `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: konštanty ID funkcií typu `UInt32` pre jednotlivé vzdialené procedúry
