# bench

උළු උප්‍රාංශ අතර හිමි වන උසම්චාරය මයික්‍රෝ-බෙන්චමාක් සහාය පුස්තකාලයක්, ස්වයංයෝග්‍ය මධ්‍යස්ථාන කාල මිනුම්කරු, නිර්ණයාත්මක පරීක්ෂා දත්ත නිර්මාණකරු සහ JSON මිනුම්කරු සැකසුම් උපකරණ සපයන අතර, Native, Wasm, Wasm-GC සහ JS ඉලක්ක වලට අනුගමනය කරයි.

## භාවිතා උදාහරණ

`moon.pkg` තුළ ආයාත කරන්න:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

ස්වයංයෝග්‍ය මධ්‍යස්ථාන කාල මිනුම්කරුවෙන් සමකාලීන සහ අසමකාලීන කෝර් කාලය මැන, එකම ව්‍යුහගත මිනුම්කරු ප්‍රතිදානය කරන්න:

```moonbit
// නිර්ණයාත්මක ආදානය කපුරුවක් සෑදී ස්වයංයෝ
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// බයිට් ප්‍රවාහන ආකාරයෙන් JSON දර්ශක ප්‍රදානය කරයි
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## අතුරුමුහුණත විස්තරය

### ස්වයංඡීව මධ්‍යස්ථ කාලනය

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`：එක වාර්ම්-අප් එකක් හෝ කාල මාදිලියක් මඟින් අනුකරණ වාර ගණන සූක්ෂ්මව සකසා `(median_us, xor_sink)` ආපසු ලබා දේ
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：අසමකාලීන වැඩ බරේ සෑම චක්‍රයක මධ්‍යම මයික්‍රෝ තත්පර වියදම මනි

### නිර්ද්‍රව්‍ය දත්ත සහ JSON දර්ශක

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：සමාධාෘත මූලාශ්‍ර පරීක්ෂණ අතර ප්‍රතිනිෂ්පාදනය කළ හැකි ව්‍යාජ-අහඹු බයිට් අනුක්‍රමයක් උත්පාදනය කරයි
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：සම්මත මූලාශ්‍ර පරීක්ෂණ ප්‍රතිඵල JSON වස්තු ගොඩනඟයි

මූල කේතය සහ පරීක්ෂණ [bench](https://atomgit.com/anydb/api/tree/main/bench) හි බලන්න。
