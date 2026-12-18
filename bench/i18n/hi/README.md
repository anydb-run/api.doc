# bench

उप-पैकेज के बीच साझा प्रदर्शन माइक्रो-बेंचमार्क यूटिलिटी लाइब्रेरी, जिसमें एडैप्टिव मीडियन टाइमर, डिटर्मिनिस्टिक टेस्ट डेटा बिल्डर और JSON मेट्रिक्स फॉरमैटिंग टूल शामिल हैं; Native, Wasm, Wasm-GC और JS टार्गेट का समर्थन।

## उपयोग उदाहरण

`moon.pkg` में शामिल करें:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

एडैप्टिव मीडियन टाइमर से सिंक्रोनस और असिंक्रोनस कोरल समय मापें, तथा एकसंगत संरचित मेट्रिक्स आउटपुट करें:

```moonbit
// डिटर्मिनिस्टिक इनपुट स्लाइस तैयार करें और एडैप्टिव माइक्रो-बेंचमार्क टाइमिंग चलाएँ
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// बाइट थ्रूपुट प्रारूप में JSON मेट्रिक्स आउटपुट करें
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## इंटरफ़ेस विवरण

### एडैप्टिव मीडियन टाइमिंग

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: एकल वार्म-अप या समय बजट से कैलिब्रेटेड इटरेशन संख्या और `(median_us, xor_sink)` लौटाना
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: असिंक्रोनस वर्कलोड की प्रति राउंड मीडियन माइक्रोसेकंड समय मापना

### डिटर्मिनिस्टिक डेटा और JSON मेट्रिक्स

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: बेंचमार्क-क्रॉस में पुनरुत्पादित करने योग्य योज्य-अव्यावहारिक बाइट शृंखला उत्पन्न करना
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: मानक बेंचमार्क परिणाम JSON ऑबजेक्ट निर्मित करना

स्रोत कोड और परीक्षण [bench](https://atomgit.com/anydb/api/tree/main/bench) में देखें।
