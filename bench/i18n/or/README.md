# bench

ସବ୍‌ପ୍ୟାକେଜ୍‌ଗୁଡ଼ିକ ମଧ୍ୟରେ ସେୟାର୍ କରାଯାଉଥିବା ପ୍ରଦର୍ଶନ ମାଇକ୍ରୋବେଞ୍ଚମାର୍କ ସହାୟକ ଲାଇବ୍ରେରି, ଯାହା ଆଡାପ୍ଟିଭ୍ ମିଡିଆନ୍ ଟାଇମର୍, ନିର୍ଦ୍ଧାରିତ ପରୀକ୍ଷଣ ଡାଟା ବିଲ୍ଡର୍ ଏବଂ JSON ମେଟ୍ରିକ୍ସ ଫର୍ମାଟ୍ଟିଂ ଟୁଲ୍ ପ୍ରଦାନ କରେ, Native, Wasm, Wasm-GC ଓ JS ଟାର୍ଗେଟ୍‌ଗୁଡ଼ିକୁ ସମର୍ଥନ କରେ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଆମଦାନି କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

ଆଡାପ୍ଟିଭ୍ ମିଡିଆନ୍ ଟାଇମର୍ ବ୍ୟବହାର କରି ସିଙ୍କ୍ରୋନସ୍ ଓ ଆସିଙ୍କ୍ରୋନସ୍ କର୍ଣ୍ଣେଲ୍ ସମୟ-ଖର୍ଚ୍ଚ ମାପନ୍ତୁ, ଏବଂ ଏକକରୂପ ଗଠନାତ୍ମକ ମେଟ୍ରିକ୍ସ ଆଉଟପୁଟ୍ କରନ୍ତୁ:

```moonbit
// ନିର୍ଦ୍ଧାରିତ ଇନ୍‌ପୁଟ୍ ସ୍ଲାଇସ୍ ପ୍ରସ୍ତୁତ କରି ଆଡାପ୍ଟିଭ୍ ମାଇକ୍ରୋବେଞ୍ଚମାର୍କ ଟାଇମିଂ ସଂପାଦନ କରନ୍ତୁ
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// ବାଇଟ୍ ଥ୍ରୁପୁଟ୍ ଫର୍ମାଟରେ JSON ମେଟ୍ରିକ୍ସ ଆଉଟପୁଟ୍ କରନ୍ତୁ
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ଇଣ୍ଟରଫେସ୍ ବ୍ୟାଖ୍ୟା

### ଆଡାପ୍ଟିଭ୍ ମିଡିଆନ୍ ଟାଇମିଂ

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: ଗୋଟିଏ ପ୍ରିହିଟ୍ କିମ୍ବା ସମୟ ବଜେଟ୍ ମାଧ୍ୟମରେ ଇଟରେସନ୍ ସଂଖ୍ୟା କ୍ୟାଲିବ୍ରେଟ୍ କରି `(median_us, xor_sink)` ଫେରାଏ
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: ଆସିଙ୍କ୍ରୋନସ୍ କାର୍ଯ୍ୟଭାରର ପ୍ରତି ରାଉଣ୍ଡ ମିଡିଆନ୍ ମାଇକ୍ରୋସେକେଣ୍ଡ ଖର୍ଚ୍ଚ ମାପେ

### ନିର୍ଦ୍ଧାରିତ ଡାଟା ଓ JSON ମେଟ୍ରିକ୍ସ

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: ବେଞ୍ଚମାର୍କଗୁଡ଼ିକ ମଧ୍ୟରେ ପୁନରୁତ୍ପାଦନଯୋଗ୍ୟ ସ୍ୟୁଡୋ-ର୍ୟାଣ୍ଡମ୍ ବାଇଟ୍ ଅନୁକ୍ରମ ସୃଷ୍ଟି କରେ
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: ମାନକ ବେଞ୍ଚମାର୍କ ଫଳାଫଳ JSON ଅବଜେକ୍ଟ ତିଆରି କରେ

ସୋର୍ସ କୋଡ୍ ଓ ପରୀକ୍ଷଣଗୁଡ଼ିକ [bench](https://atomgit.com/anydb/api/tree/main/bench) ରେ ଦେଖନ୍ତୁ।
