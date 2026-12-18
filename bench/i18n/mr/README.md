# bench

उप-पॅकेजमध्ये सामायिक केलेली प्रदर्शन मायक्रोबेनचमार्क सहाय्यक लायब्ररी, ज्यात ऑडॅप्टिव्ह मीडियन टायमर, निश्चित चाचणी-डेटा बिल्डर व JSON मेट्रिक्स फॉरमॅटिंग टूल उपलब्ध आहे; Native, Wasm, Wasm-GC व JS टार्गेट्स समर्थित करत आहे.

## वापर उदाहरणे

`moon.pkg` मध्ये आणतः

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

सिंक व असिंक कोरचा वेळ मोजण्यासाठी ऑडॅप्टिव्ह मीडियन टायमर वापरून एकसंध संरचनात्मक मेट्रिक्स काढा:

```moonbit
// निश्चित इनपुट स्लाइस तयार करून ऑडॅप्टिव्ह मायक्रोबेनच टायमिंग चालवा
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// बाइट थ्रूपुट फॉरमॅटमध्ये JSON मेट्रिक्स काढा
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## इंटरफेस स्पष्टीकरण

### ऑडॅप्टिव्ह मीडियन टायमिंग

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: एका वेळच्या प्रीहिट किंवा वेळ-बजेटद्वारे इटरेशन संख्या कॅलिब्रेट करून `(median_us, xor_sink)` परत देते
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: असिंक वर्कलोडच्या प्रत्येक राउंडची मीडियन मायक्रोसेकंड खर्च मोजते

### निश्चित डेटा व JSON मेट्रिक्स

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: विविध बेनचमार्कमध्ये पुन्हा-उत्पादनशील प्युडो-रँडम बाइट सिक्वेन्स तयार करते
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: प्रमाणित बेनचमार्क निकषाचे JSON ऑब्जेक्ट तयार करते

सोर्स कोड व चाचण्या [bench](https://atomgit.com/anydb/api/tree/main/bench) पहा.
