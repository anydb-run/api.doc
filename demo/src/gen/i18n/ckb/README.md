# demo/app/gen

پاکێجی چەسپێنەری دابەشکردنی ڕێڕەوی RPC و کۆدکەر/کۆدشکێنەری پارامیتەر کە بە شێوەی خۆکار لەلایەن [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) بۆ ئەپی نموونە دروستکراوە، بە دەست دەستکاری مەکە.

هەموو فەنکشنە ئاسینکرۆنە گشتییەکانی [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) و [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) کۆدەکاتەوە، وە ثابتی ئایدی فەنکشنی ژمارەیی جێگیر، ئاداپتەری خاڵی سەرڤیس و فەنکشنی هاوپێچکردنی یەک‌کلیک پێشکەش دەکات.

## دروستکردنەوەی نوێ

دوای دەستکاریکردنی پێناسەکانی ڕووکاری ژێر `demo/app/api`، ژێرەوەری کۆدەکە بەڕێوەببە بۆ نوێکردنەوەی ئەم پاکێجە و ڕاگەیێنەرەکانی پێشەوە:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ڕووکاری هەناردەکراو

- `mount(router, cfg?)`: ڕێڕەوی `PUT /todo` و `PUT /probe` لە `@srv.Router` هاوپێچ دەکات و ڕاوتەرەکە دەگەڕێنێتەوە
- `todo_service(cfg?)` / `probe_service(cfg?)`: بە جیاوازی نموونەی `@core.RpcService` بۆ گرووپی هاوتا دروست دەکات
- `TodoHandler` / `ProbeHandler`: جۆری دابەشکەری وێستایی کە `@core.RpcHandler` جێبەجێ دەکات
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ثابتی ئایدی فەنکشنی `UInt32` ی هاوتا بۆ هەر پرۆسەیەکی دوور
