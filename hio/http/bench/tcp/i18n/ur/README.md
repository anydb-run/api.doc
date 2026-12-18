# http/bench/tcp

HTTP/1.1 لوپ بیک TCP سرور کے تھروپٹ کا تقابلی بینچ مارک، ایک ہی مقامی لوپ بیک پر متوازی دباؤ کے ٹیسٹ میں خود تیار کردہ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) اور سرکاری `moonbitlang/core/async/http` سرور کی کارکردگی کا موازنہ۔

میموری لیول کے مائیکرو بینچ مارک کے لیے [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) دیکھیں۔

## چلانے کا طریقہ

یہ بینچ مارک صرف Native ٹارگٹ سپورٹ کرتا ہے؛ براہِ راست چلا کر یا مجموعی اسکریپٹ کے ذریعے تھروپٹ کا تقابلی نتیجہ اخذ کیا جا سکتا ہے:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## جائزے کے پروجیکٹس

- `tcp_get_c1_300`: ایک مستقل کنکشن پر مسلسل `GET /health` درخواستیں
- `tcp_get_c16_1600`: متعدد متوازی مستقل کنکشنز پر `GET /health` درخواستیں
- `tcp_put128_c16_1600`: متعدد متوازی مستقل کنکشنز پر 128 بائٹس لوڈ کے ساتھ `PUT /echo` ایکو درخواستیں
