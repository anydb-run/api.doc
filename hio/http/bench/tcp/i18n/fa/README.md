# http/bench/tcp

معیار مقایسهٔ عملکرد سرور TCP حلقه‌بستهٔ HTTP/1.1؛ در شرایط تست فشار هم‌زمان محلی، عملکرد سرور اختصاصی [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) را با سرور رسمی `moonbitlang/core/async/http` مقایسه می‌کند.

برای معیارهای میکرو سطح حافظه، به [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) مراجعه کنید.

## نحوهٔ اجرا

این معیار تنها هدف Native را پشتیبانی می‌کند؛ می‌توان آن را مستقیماً اجرا کرد یا از طریق اسکریپت جمع‌بندی، خروجی مقایسهٔ عملکرد را دریافت کرد:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## موارد ارزیابی

- `tcp_get_c1_300`: درخواست‌های متوالی `GET /health` از طریق یک اتصال پایدار
- `tcp_get_c16_1600`: درخواست‌های `GET /health` از طریق چندین اتصال پایدار و هم‌زمان
- `tcp_put128_c16_1600`: درخواست‌های اکو `PUT /echo` با بار مفید 128 بایتی از طریق چندین اتصال پایدار و هم‌زمان
