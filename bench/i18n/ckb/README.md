# bench

کتێبخانەیەکی هاوبەشی مایکرۆبنچمارکی کرداری لە نێو ژێرپاکێجەکاندا، کە کاتگرتەری ڕێکسەندنەوەیی مەیانەیی، دروستکەری داتای تاقیکردنەوەی دیاریکراو و ئامرازەکانی ڕێکخستنی شێوەزاری پێوەری JSON پێشکەش دەکات، و پشتگیری ئامانجەکانی Native، Wasm، Wasm-GC و JS دەکات.

## نموونەی بەکارهێنان

لە `moon.pkg` یداخراو:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

بە کاتگرتەری ڕێکسەندنەوەیی مەیانەیی، کاتی ناوەڕاستی کارە هاوسەنگ و نەهاوسەنگەکان دەسنووسدێت و پێوەرە ڕێکوپێکراوەکانی پێکداو دەخاتە دەرەوە:

```moonbit
// چێکردنی خراوەی داتای دیاریکراو و جێبەجێکردنی کاتبردنی مایکرۆبنچمارکی ڕێکسەندنەوەیی
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// خەرجکردنی پێوەرەکانی JSON بە شێوەی ڕوودانی بایت
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ڕوونکردنەوەی دەرگاکان

### کاتبردنی ڕێکسەندنەوەیی مەیانەیی

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: لە ڕێگای پشکی ڕووکارکردن یان بودجەی کاتی، ژمارەی دووبارەبوونەوەکان ڕێک دەخاتەوە و `(median_us, xor_sink)` دەگەڕێنێتەوە
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: کاتی مەیانەیی میکرۆچرکەیی هەر جارێکە بۆ بارەکارە نەهاوسەنگەکان دەسنووسدێت

### داتای دیاریکراو و پێوەرەکانی JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: دۆزینەوەی زنجیرەی بایتە ڕەندۆمی ڕەتکراوی ڕەتکراوی ڕەتکراوە لە نێو تاقیکردنەوەکانی بنچمارک
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: دروستکردنی ئامرازە ستانداردی JSON بۆ ئەنجامە بنچمارکەکان

سەرچەمە ڕەسەن و تاقیکردنەوەکان لە [bench](https://atomgit.com/anydb/api/tree/main/bench) دەدۆزرێنەوە.
