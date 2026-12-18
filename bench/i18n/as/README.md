# bench

সাবপেকেজসমূহৰ মাজত সাৰ্বজনীন পৰফৰ্মেন্স মাইক্ৰো-বেঞ্চমাৰ্ক সহায়ক লাইব্ৰেৰী, যিয়ে ৰিহাইৰাপ্ৰিমীয়া মিডিয়ান টাইমাৰ, নিৰ্ধাৰিত টেষ্ট ডেটা বিল্ডাৰ আৰু JSON মেট্ৰিক ফৰ্মেটাৰ সঁজুলি প্ৰদান কৰে; Native, Wasm, Wasm-GC আৰু JS টাৰ্গেট সমৰ্থিত।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত সোমোৱা:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

ৰিহাইৰাপ্ৰিমীয়া মিডিয়ান টাইমাৰ ব্যৱহাৰ কৰি সিংক্ৰেনাচাস আৰু অ-সিংক্ৰেনাচাস কোৰেলৰ সময় জুখি, একীভূত সংগঠিত মিট্ৰিক নিৰ্গত কৰা:

```moonbit
// নিৰ্ধাৰিত ইনপুট স্লাইচ প্ৰস্তুত কৰি ৰিহাইৰাপ্ৰিমীয়া মাইক্ৰবেঞ্চমাৰ্ক টাইমিং চলাওৱা
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// বাইট থ্ৰুপুট ৰূপত JSON মিট্ৰিক নিৰ্গত কৰা
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ইন্টাৰফেচ বিৱৰণ

### ৰিহাইৰাপ্ৰিমীয়া মিডিয়ান টাইমিং

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: একবাৰ হিট বা সময়ৰ বাজেটৰ জৰিয়তে ইটেৰেশ্যন সংখ্যা কেলিব্ৰেট কৰি `(median_us, xor_sink)` প্ৰতিৱৰ্তন কৰে
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: অ-সিংক্ৰেনাচাস ৱৰ্কলাডৰ প্ৰতি ৰাউণ্ডৰ মিডিয়ান মাইক্ৰ'ছেকেণ্ড সময় জুখে

### নিৰ্ধাৰিত ډাটা আৰু JSON মিট্ৰিক

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: বেঞ্চমাৰ্ক টেষ্টসমূহত পুনৰ্নিৰ্মিত জোৱাৰীয় বাইট শ্ৰেণী উৎপাদন কৰে
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: মানক বেঞ্চমাৰ্ক ফলাফলৰ JSON অবজেক্ট নিৰ্মাণ কৰে

সৰ্স কোড আৰু টেষ্ট [bench](https://atomgit.com/anydb/api/tree/main/bench)-ত চাওক।
