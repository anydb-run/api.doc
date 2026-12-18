# lb

শুদ্ধ MoonBit-ত ৰূপায়িত লোড বেলেঞ্চিং আৰু এক্সপোনেন্সিয়েল বেকঅফ এলগৰিদমৰ লাইব্ৰেৰী, কোনো বাহ্যিক নিৰ্ভৰতা নাই; একে সময়তে Native, Wasm-GC, Wasm আৰু JS লক্ষ্যসমূহক সমৰ্থন কৰে।

স্মুথ ৱেইটেড ৰাউণ্ড-ৰবিন, সমসম্ভাৱ্য আৰু ৱেইটেড যাদৃচ্ছিক শাফলিং, তথা জিটাৰযুক্ত ট্ৰাংকেটেড এক্সপোনেন্সিয়েল বেকঅফ এলগৰিদমসমূহ পৃথক কৰি ৰখা হৈছে; সিস্টেম ঘড়ী বা যাদৃচ্ছিক উৎসৰ সৈতে বান্ধ খোৱা নাই, যাৰ ফলত নিৰ্ণায়ক একক পৰীক্ষা আৰু ক্ৰছ-প্লেটফৰ্ম পুনঃব্যৱহাৰ সহজ হয়।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/lb",
}
```

এক্সপোনেন্সিয়েল বেকঅফ আৰু স্মুথ ৱেইটেড ৰাউণ্ড-ৰবিন শিডিউলাৰ কনফিগাৰ কৰক:

```moonbit
// attempt-তম পুনঃসংযোগৰ বিলম্ব গণনা কৰক, সৰ্বোচ্চ সীমাৰে সীমাবদ্ধ কৰি জিটাৰ নীতি প্ৰয়োগ কৰক
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// ওজন অনুসৰি স্মুথ ৱেইটেড ৰাউণ্ড-ৰবিন শিডিউলাৰ সৃষ্টি কৰক
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// প্ৰাৰ্থী নোডসমূহৰ স্লাইচৰ ফেইলঅ’ভাৰ ক্ৰম ইন-প্লেচে গণনা কৰক
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## এলগৰিদম আৰু বৈশিষ্ট্যসমূহ

- `Swrr`-এ সকলো নোডৰ ওজন সমান হ’লে ধ্ৰুৱক সময়ৰ কাৰ্চাৰ ৰাউণ্ড-ৰবিন দ্ৰুত পথ ব্যৱহাৰ কৰে; ওজন অসমান হ’লে স্মুথ বিতৰণ বজাই ৰাখি উচ্চ ওজনৰ নোডসমূহৰ লাগাতাৰ বিস্ফোৰণ ৰোধ কৰে
- `Swrr::order_subset`, `uniform_shuffle` আৰু `weighted_shuffle`—আটাইবোৰে সূচী-পৰিসৰৰ ভিত্তিত ইন-প্লেচ পুনৰ্বিন্যাস সমৰ্থন কৰে, স্লাইচৰ কোনো অতিৰিক্ত আবণ্টন নাই
- `Backoff::delay_ms`-ত bit operation ব্যৱহাৰ কৰি upper limit truncate কৰা হয়, `Int64` arithmetic-ৰে shift overflow ৰোধ কৰা হয়, আৰু `None`, `Full` আৰু `Equal` jitter support কৰা হয়

## Interface description

### সীমিত সূচকীয় প্ৰত্যাহাৰ

- `Jitter`：কঁপনি প্ৰকাৰ এনামাৰেচন（`None`、`Full`、`Equal`）
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: config তৈয়াৰ কৰি backoff milliseconds গণনা কৰা

### Smoothed weighted round-robin আৰু shuffle

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: scheduling state তৈয়াৰ আৰু reset কৰা
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: পৰৱৰ্তী node select কৰা অথবা candidate slice-ৰ বাবে priority sequence ধাৰণ কৰা
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: without-replacement equal-weight আৰু weighted shuffle

### Error types

- `LbError`: `InvalidBackoff` আৰু `InvalidWeights` থাকে, `message()` method provide কৰে

Source code আৰু tests-লৈ [lb](https://github.com/anydb-run/api/tree/main/lb) চাওক।
