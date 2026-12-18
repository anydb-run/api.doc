# demo/app/gen

بستهٔ چسب برای توزیع مسیریابی RPC و رمزگذاری/رمزگشایی پارامترها، به‌صورت خودکار توسط [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) برای برنامهٔ نمونه ساخته شده است؛ لطفاً به‌صورت دستی آن را ویرایش نکنید.

خلاصه‌ای از تمام توابع ناهمگام عمومی در [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) و [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) است؛ ثابت‌های شناسهٔ عددی پایدار، سازگارکنندهٔ نقاط پایانی سمت سرور و تابع اتصال یک‌کلیکی را ارائه می‌دهد.

## بازتولید

پس از ویرایش تعریف رابط در `demo/app/api`، مولد کد را اجرا کنید تا این بسته و تعاریف سمت کاربر به‌روزرسانی شوند:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## رابط‌های خروجی

- `mount(router, cfg?)` مسیرهای `PUT /todo` و `PUT /probe` را به `@srv.Router` متصل می‌کند و روتر را برمی‌گرداند
- `todo_service(cfg?)` / `probe_service(cfg?)` به‌ترتیب نمونهٔ `@core.RpcService` مربوط به هر گروه را می‌سازند
- `TodoHandler` / `ProbeHandler` انواع توزیع‌کنندهٔ ایستا هستند که `@core.RpcHandler` را پیاده‌سازی می‌کنند
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS` ثابت‌های شناسهٔ تابع از نوع `UInt32`، یک‌به‌یک متناظر با هر فراخوان از راه دور
