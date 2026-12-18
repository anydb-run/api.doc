# demo/app/gen

Rásadreifingar- og gagnaþýðingarpakki fyrir RPC-rásir, sjálfkrafa gerður af [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) fyrir sýnishugbúnað; ekki breyta handvirkt.

Sameinar allar opinberu ósamhliðu aðgerðir úr [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) og [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) og býður stöðugar tölulegar stöðugildir fyrir aðgerðarauðkenni, aðlögunartæki fyrir þjónustuaðstaður og sjálfvirk festingaraðgerð.

## Endurgerð

Eftir að breytt hefur verið viðmótsyfirlýsingunum undir `demo/app/api`, keyrðu kóðagerðartækið til að uppfæra þennan pakka og framenda-yfirlýsingar:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Útflutningsviðmót

- `mount(router, cfg?)`: Festir `PUT /todo` og `PUT /probe` rásirnar við `@srv.Router` og skilar rásastýringunni
- `todo_service(cfg?)` / `probe_service(cfg?)`: Mynda `@core.RpcService`-stofnanir fyrir viðeigandi hópa
- `TodoHandler` / `ProbeHandler`: Kyrrstæðar dreifingarsterðir sem innleiða `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: `UInt32`-stöðugildir fyrir aðgerðarauðkenni hvers fjarverkferlis
