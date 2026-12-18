# bench

उप-प्याकेजहरूबीच साझा गरिने प्रदर्शन माइक्रो-बेन्चमार्क सहायक लाइब्रेरी, जसले अनुकूली माध्यिका टाइमर, निश्चिततापूर्ण परीक्षण डेटा बिल्डर र JSON मेट्रिक्स फर्म्याटर उपलब्ध गराउँछ; Native, Wasm, Wasm-GC र JS लक्ष्यहरूलाई समर्थन गर्छ।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

अनुकूली माध्यिका टाइमर प्रयोग गरी सिङ्क्रोनस र एसिङ्क्रोनस कर्नेलको समय खपत मापन गर्नुहोस् र एकीकृत संरचित मेट्रिक्स आउटपुट गर्नुहोस्:

```moonbit
// निश्चिततापूर्ण इनपुट स्लाइस तयार पारेर अनुकूली माइक्रो-बेन्चमार्क टाइमिङ चलाउनुहोस्
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// बाइट थ्रुपुट फर्म्याटमा JSON मेट्रिक्स आउटपुट गर्नुहोस्
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## इन्टरफेस विवरण

### अनुकूली माध्यिका टाइमिङ

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: एकपटकको वार्म-अप वा समय बजेटमार्फत इटरेसन सङ्ख्या क्यालिब्रेट गरी `(median_us, xor_sink)` फिर्ता गर्छ
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: एसिङ्क्रोनस वर्कलोडको प्रत्येक राउन्डको माध्यिका माइक्रोसेकन्ड खपत मापन गर्छ

### निश्चिततापूर्ण डेटा र JSON मेट्रिक्स

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: विभिन्न बेन्चमार्क परीक्षणहरूमा पुनरुत्पादनयोग्य छद्म-यादृच्छिक बाइट अनुक्रम उत्पन्न गर्छ
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: मानक बेन्चमार्क परिणामको JSON वस्तु निर्माण गर्छ

सोर्स कोड र परीक्षणहरू [bench](https://atomgit.com/anydb/api/tree/main/bench) मा हेर्नुहोस्।
