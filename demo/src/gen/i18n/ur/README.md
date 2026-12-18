# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) کے ذریعے نمونہ ایپلیکیشن کے لیے خودکار طور پر تیار کردہ RPC روٹنگ تقسیم اور پیرامیٹر انکوڈنگ/ڈیکوڈنگ جلائی پیکج، براہِ کرم اسے دستی طور پر ایڈٹ نہ کریں۔

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) اور [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) میں موجود تمام عوامی ایسنک فنکشنز کو یکجا کرتا ہے، مستحکم عددی فنکشن ID مستقلات، سرور سائیڈ اینڈ پوائنٹ ایڈاپٹرز اور ایک کلک سے فنکشنز منسلک کرنے کی سہولت فراہم کرتا ہے۔

## دوبارہ تیار کریں

`demo/app/api` کے تحت انٹرفیس کی تعریفوں میں ترمیم کرنے کے بعد، اس پیکج اور فرنٹ اینڈ ڈیکلریشنز کو اپ ڈیٹ کرنے کے لیے کوڈ جنریٹر چلائیں:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## انٹرفیس ایکسپورٹ کریں

- `mount(router, cfg?)`: `PUT /todo` اور `PUT /probe` روٹس کو `@srv.Router` سے منسلک کرتا ہے اور روٹر واپس کرتا ہے
- `todo_service(cfg?)` / `probe_service(cfg?)`: بالترتیب متعلقہ گروپس کے لیے `@core.RpcService` انسٹانسز تیار کرتے ہیں
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` کی اسٹیٹک ڈسٹریبیوٹر ٹائپس کو نافذ کرتے ہیں
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ہر ریموٹ پروسیجر کے لیے `UInt32` فنکشن ID مستقلات
