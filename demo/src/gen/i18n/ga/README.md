# demo/app/gen

Pacáiste gluinge do dháileadh bealaigh RPC agus d'ionchódú/dhíghnéitheú paraiméadar, a ghintear go huathoibríoch do chur láimhseachán samplach ag [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen); ná hoibrigh leis go lámhach.

Comhtháthaítear na feidhmeanna asioncronacha poiblí uile in [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) agus [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), agus soláthraítear tairisigh tairbheachta d'IDanna feidhme, comhshóirí deiridh freastalaí agus feidhm le naisc le haon chliceáil.

## Athghiniúint

Tar éis sainmhínithe na gcomhéadan faoi `demo/app/api` a mhodhnú, reáchtáil an gineadóir cód chun an pacáiste seo agus na dearbhuithe tosaigh a nuashonrú:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Comhéadan eascairthe

- `mount(router, cfg?)`: naisc na bealaigh `PUT /todo` agus `PUT /probe` le `@srv.Router` agus tabhair an ródaitheoir ar ais
- `todo_service(cfg?)` / `probe_service(cfg?)`: cruthaigh samplaí `@core.RpcService` don ghrúpa comhfhreagrach faoi seach
- `TodoHandler` / `ProbeHandler`: cineálacha seasta dáileora a chomhlíonann `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: tairisigh `UInt32` d'IDanna feidhme do gach próiseas iargúlta
