# demo/app/gen

Pasgan-gluing airson sgaoileadh rathaidean RPC agus còdachadh/de-chòdachadh paramadairean, air a ghineadh gu fèin-obrachail le [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) airson an aplacaid eisimpleir; na deasaich gu làimh.

A' cruinneachadh nan gnìomhan asioncronach fosgailte uile ann an [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) agus [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), a' toirt seachad cunbhalan ID gnìomh àireamhaile seasmhach, co-aoisean deireadh-fhrithealaidh, agus gnìomhan ceangail aon bhriogaidh.

## Ath-ghineadh

Às dèidh do mhìneachaidhean eadar-aghaidh fo `demo/app/api` atharrachadh, ruith an gineadair-còd gus am pasgan seo agus na mìneachaidhean aghaidh-roinn ùrachadh:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eadar-aghaidhean a-mach

- `mount(router, cfg?)`: Ceanglaich rathaidean `PUT /todo` agus `PUT /probe` ri `@srv.Router` agus till an router
- `todo_service(cfg?)` / `probe_service(cfg?)`: Cruthaich còpanan de `@core.RpcService` airson gach buidhinn, fa leth
- `TodoHandler` / `ProbeHandler`: Seòrsaichean sgaoilidh stèidhichte a tha a' coileanadh `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Cunbhalan ID gnìomh `UInt32` airson gach pròiseas iomallach
