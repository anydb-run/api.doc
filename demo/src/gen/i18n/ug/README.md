# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) تەرىپىدىن مىساللىق قوللىنىشچان پروگرامما ئۈچۈن ئاپتوماتىك ھاسىل قىلىنغان RPC يول تارقىتىش ۋە پارامېتىر كودلاش-كوددىن ھالقىلىنىش يېپىشما قاپى، قولدا تەھرىرلىمەڭ.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ۋە [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) دىكى بارلىق ئاشكارا ئاسىنكرون فۇنكسىيەلەرنى يىغىنچاقلاپ، مۇقىم سانلىق فۇنكسىيە ID تۇراقلىق قىممەتلىرى، مۇلازىمەتچى ئۇچ نۇقتا ماسلاشتۇرغۇچلىرى ۋە بىر كۇنۇپكا بىلەن ئورۇنلاشتۇرۇش فۇنكسىيەلىرىنى تەمىنلەيدۇ.

## قايتا ھاسىل قىلىش

`demo/app/api` ئاستىدىكى ئارايۈز بەلگىلىمىلىرىنى ئۆزگەرتكەندىن كېيىن، كود ھاسىللىغۇچنى يۈرگۈزۈپ بۇ قاپ ۋە ئالدى تەرەپ بايانلىرىنى يېڭىلاڭ:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ئارايۈزنى ئېكسپورت قىلىش

- `mount(router, cfg?)`: `PUT /todo` ۋە `PUT /probe` يوللىرىنى `@srv.Router` غا ئورۇنلاشتۇرۇپ، يول ئېلېكتورىنى قايتۇرىدۇ
- `todo_service(cfg?)` / `probe_service(cfg?)`: ئايرىم-ئايرىم ھالدا مۇناسىۋەتلىك گۇرۇپپىلارنىڭ `@core.RpcService` نۇسخىلىرىنى قۇرىدۇ
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` نى ئەمەلگە ئاشۇرىدىغان تۇراقلىق تارقىتىش تىپلىرى
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ھەر بىر يىراق مەنزىلىك جەريانغا ماس كېلىدىغان `UInt32` فۇنكسىيە ID تۇراقلىق قىممەتلىرى
