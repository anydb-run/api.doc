# bench

کثیر سب پیکج شیئر کی جانے والی پرفارمنس مائیکرو بینچ مارکنگ کی معاون لائبریری، جو ایڈاپٹو میڈین ٹائمر، ڈیٹرمنسٹک ٹیسٹ ڈیٹا بلڈر اور JSON میٹرکس فارمیٹر فراہم کرتی ہے، اور Native، Wasm، Wasm-GC اور JS اہداف کی حمایت کرتی ہے۔

## استعمال کی مثال

`moon.pkg` میں شامل کریں:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

ایڈاپٹو میڈین ٹائمر کے ذریعے متناظر اور غیر متناظر کرنل کے وقت ناپیں اور یکساں ساخت یافتہ میٹرکس آؤٹ پٹ کریں:

```moonbit
// ڈیٹرمنسٹک ان پٹ سلائس تیار کریں اور ایڈاپٹو مائیکرو بینچ ٹائمنگ انجام دیں
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// بائٹ تھروپٹ فارمیٹ میں JSON میٹرکس آؤٹ پٹ کریں
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## انٹرفیس کی وضاحت

### ایڈاپٹو میڈین ٹائمنگ

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: ایک بار وارم اپ یا وقت کی حد کے ذریعے تکراروں کی تعداد کی کالیبریشن کرکے `(median_us, xor_sink)` واپس کرتا ہے
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: غیر متناظر ورک لوڈ کے ہر دور کی میڈین مائیکروسیکنڈ کھپت ناپتا ہے

### ڈیٹرمنسٹک ڈیٹا اور JSON میٹرکس

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: بینچ مارک ٹیسٹس میں دوبارہ تیار کیے جا سکنے والے جعلی بے ترتیب بائٹ سلسلے بناتا ہے
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: معیاری بینچ مارک نتائج کا JSON آبجیکٹ بناتا ہے

ماخذ کوڈ اور ٹیسٹ [bench](https://atomgit.com/anydb/api/tree/main/bench) میں موجود ہیں۔
