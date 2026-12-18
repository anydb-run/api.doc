# bench

సబ్-ప్యాకేజీల మధ్య పంచుకునే పనితీరు మైక్రో-బెంక్‌మార్క్ సహాయక లైబ్రరీ, అనుకూల మధ్యకాల సమయ నిర్మాత, నిర్ధిష్ట పరీక్ష డేటా నిర్మాత మరియు JSON సూచకాలి వ్యవస్థీకరణ సాధనాలను అందిస్తుంది, Native, Wasm, Wasm-GC మరియు JS లక్ష్యాలకు మద్దతు ఇస్తుంది.

## ఉపయోగ ఉదాహరణలు

`moon.pkg` లో చేర్చండి：

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

అనుకూల మధ్యకాల టైమర్ను ఉపయోగించి సింక్రొనస్ మరియు అసింక్రొనస్ కెర్నల్ వ్యయాలను కొలిచి, ఏకీకృత నిర్మాణాత్మక సూచకాలి నిర్గమించండి：

```moonbit
// నిర్ధిష్ట ఇన్‌పుట్ స్లైస్‌లను సిద్ధం చేసి అనుకూల మైక్రో-బెంక్‌మార్క్ సమయ నిర్మాతను నడపండి
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// బైట్ థ్రు‌పెట్ ఫార్మాట్‌లో JSON సూచకాలి నిర్గమించండి
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ఇంటర్‌ఫేస్ వివరణ

### అనుకూల మధ్యకాల సమయ నిర్మాత

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`：ఏకేతిక ప్రీహీట్ లేదా సమయ బడ్జెట్ ద్వారా ఇటరేషన్ల సంఖ్యను కాలిబ్రేట్ చేసి `(median_us, xor_sink)` వాపసీ చేస్తుంది
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`：అసింక్రొనస్ వర్క్‌లోడ్‌ యొక్క ప్రతి రౌండ్ మధ్యకాల మైక్రోసెకండ్ వ్యయాన్ని కొలుస్తుంది

### నిర్ధిష్ట డేటా మరియు JSON సూచకాలు

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`：బెంక్‌మార్క్ పరీక్షల మధ్య పునరుత్పత్తి చేయగల వ్యతిరేక-యాదృచ్ఛిక బైట్ శ్రేణులను సృష్టిస్తుంది
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`：ప్రామాణిక బెంక్‌మార్క్ ఫలితం JSON వస్తువులను నిర్మిస్తుంది

వాహనీయ కోడ్ మరియు పరీక్షలకు [bench](https://atomgit.com/anydb/api/tree/main/bench) చూడండి.
