# bench

সাব-প্যাকেজের মধ্যে শেয়ারকৃত পারফরম্যান্স মাইক্রো-বেঞ্চমার্ক সহায়ক লাইব্রেরি, যা অ্যাডাপ্টিভ মিডিয়ান টাইমার, নির্ধারিত পরীক্ষার ডেটা বিল্ডার এবং JSON ইন্ডিকেটর ফরম্যাটার টুল প্রদান করে; Native, Wasm, Wasm-GC এবং JS টার্গেটকে সমর্থন করে।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ অন্তর্ভুক্ত করুন:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

অ্যাডাপ্টিভ মিডিয়ান টাইমার ব্যবহার করে সিংক্রোনাস ও অসিংক্রোনাস কোরেলের সময়কাল পরিমাপ করুন এবং একীভূত কাঠামোভিত্তিক ইন্ডিকেটর নির্গত করুন:

```moonbit
// নির্ধারিত ইনপুট স্লিস প্রস্তুত করুন এবং অ্যাডাপ্টিভ মাইক্রো-বেঞ্চমার্ক টাইমিং চালু করুন
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// বাইট থ্রুপুট ফরম্যাটে JSON ইন্ডিকেটর নির্গত করুন
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ইন্টারফেস বিবরণ

### অ্যাডাপ্টিভ মিডিয়ান টাইমিং

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: একবার উষ্ণকরণ বা সময়-বাজেটের মাধ্যমে ইটারেশন সংখ্যা ক্যালিব্রেট করে `(median_us, xor_sink)` প্রত্যাবর্তন করে
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: অসিংক্রোনাস ওয়ার্কলোডের প্রতি রাউন্ডের মিডিয়ান মাইক্রোসেকেন্ড সময়কাল পরিমাপ করে

### নির্ধারিত ডেটা এবং JSON ইন্ডিকেটর

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: বেঞ্চমার্ক পরীক্ষার মধ্যবর্তীতে পুনরুৎপাদনযোগ্য মৃদু-যাদৃচ্ছিক বাইট অনুক্রম তৈরি করে
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: মানক বেঞ্চমার্ক ফলাফলের JSON অবজেক্ট নির্মাণ করে

সোর্স কোড ও পরীক্ষার জন্য দেখুন [bench](https://atomgit.com/anydb/api/tree/main/bench)।
