# http/bench

مجموعهٔ میکروبنچمارک پایهٔ اجزای پروتکل HTTP، خط لولهٔ میان‌افزارها و سرویس‌های خط لوله‌ای HTTP/1.1 برای اندازه‌گیری زمان پردازش تحلیل سرآیند درخواست، توزیع مسیریابی و اتصال‌های خط لولهٔ حافظه.

شامل [http/base](https://github.com/anydb-run/api/tree/main/http/base)، [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)، [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) و [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) است؛ مقایسهٔ واقعی TCP در حلقهٔ محلی را در [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) ببینید.

## نحوهٔ اجرا

اجرای میکروبنچمارک HTTP سطح حافظه در محیط Native یا Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

اجرای یک‌دست میکروبنچمارک‌های Native و Wasm-GC و آزمون مقایسه‌ای TCP حلقهٔ محلی:

```bash
bun ./http/bench/script/run.js
```

## موارد ارزیابی

- `headers_get_set_64`: عملیات جست‌وجو، تنظیم و حذف در `Headers` بدون در نظر گرفتن بزرگی و کوچکی حروف
- `cookie_get_multi_64`: استخراج فیلد مشخص‌شده از سرآیند `Cookie` با چندین جفت کلید-مقدار توسط `@base.cookie_get`
- `router_mw_put_16`: توزیع مسیریابی درخواست `PUT` در `Router` پس از عبور از پشتهٔ میان‌افزارهای `Cors`، `RealIp` و `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: پردازش درخواست‌های خط لوله‌ای HTTP/1.1 از نوع `GET` و `PUT` توسط `@h1.serve_conn` روی خط لولهٔ حافظه
