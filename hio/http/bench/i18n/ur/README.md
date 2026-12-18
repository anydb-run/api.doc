# http/bench

HTTP پروٹوکول کے بنیادی اجزا، مڈل ویئر پائپ لائن اور HTTP/1.1 پائپ لائنڈ سروسز کے مائیکرو بینچ مارکنگ سوٹ، جس میں درخواست ہیڈرز کی پارسنگ، روٹنگ ڈسٹری بیوشن اور میموری پائپ کنکشن پراسیسنگ میں لگنے والے وقت کی پیمائش کی جاتی ہے۔

[http/base](https://github.com/anydb-run/api/tree/main/http/base)، [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)، [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) اور [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) کو کور کرتا ہے؛ حقیقی لوپ بیک TCP موازنہ کے لیے [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) دیکھیں۔

## چلانے کا طریقہ

Native یا Wasm-GC کے تحت میموری لیول HTTP مائیکرو بینچ مارکس چلائیں:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native، Wasm-GC مائیکرو بینچ مارکس اور لوپ بیک TCP کنٹرول ٹیسٹ کو ایک کلک میں چلائیں:

```bash
bun ./http/bench/script/run.js
```

## جائزہ کے آئٹمز

- `headers_get_set_64`：`Headers` میں کیس سے قطع نظر تلاش، سیٹ اور ڈیلیٹ آپریشنز
- `cookie_get_multi_64`：`@base.cookie_get` کے ذریعے متعدد کیوے ویلیو پیروں والے `Cookie` درخواست ہیڈر سے مخصوص فیلڈز کا استخراج
- `router_mw_put_16`：`Router` کی جانب سے `Cors`، `RealIp` اور `TraceLog` مڈل ویئر اسٹیک کے ذریعے `PUT` روٹنگ ڈسٹری بیوشن
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn` کے ذریعے میموری پائپ پر HTTP/1.1 پائپ لائنڈ `GET` اور `PUT` درخواستوں کی پروسیسنگ
