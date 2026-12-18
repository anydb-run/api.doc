# captcha

प्रकाशकणांवर आधारित क्लिक-आधारित कॅप्चा निर्मिती आणि तपासणी लायब्ररी; Native, Wasm, Wasm-GC आणि JS—या सर्व लक्ष्यांना समर्थन देते.

चॅलेंज प्रतिमा गतिशील WebP अॅनिमेशनमध्ये रेंडर केली जाते; अंतर्गतपणे [webp](https://github.com/anydb-run/api/tree/main/webp) वापरून हानिकारक अॅनिमेशन एन्कोडिंग केली जाते, तसेच [blake3](https://github.com/anydb-run/api/tree/main/blake3) द्वारे निश्चित की-डेरिव्हेशन आणि WyRand प्रतिकृत-यादृच्छिक प्रवाहाद्वारे स्टेटलेस हिट क्षेत्रे Rust अंमलबजावणीतील प्रत्येक निर्देशांकाशी सुसंगत राहते.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/captcha",
}
```

कॅप्चा तयार करा, परस्परक्रिया संकेत रेंडर करा, ते असिंक्रोनसपणे स्थायी करा आणि वापरकर्त्याच्या क्लिकची तपासणी करा:

```moonbit
// I/O-विना शुद्ध फंक्शन पद्धत (होस्टने स्वतः असिंक्रोनस स्टोरेज नियंत्रित करण्यासाठी योग्य)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// होस्ट असिंक्रोनसपणे स्टोरेजमध्ये लिहितो आणि तपासणीवेळी seed अॅटॉमिकपणे हटवतो; त्यानंतर क्लिकचे निर्देशांक तपासतो
@captcha.verify_clicks(cfg, salt, seed, clicks)

// असिंक्रोनस Store पद्धत (कोरुटीन सस्पेन्शनद्वारे बॅकएंड स्टोरेजशी जोडणीस समर्थन)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// चॅलेंज तयार करून असिंक्रोनसपणे store मध्ये लिहा (ttl_s~ सेकंदांची समाप्ति-अवधीसह)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips हे क्रमबद्ध SVG संकेत आकार आहेत; ch.rounds[0].webp हा गतिशील WebP बाइटस्ट्रीम आहे

// तपासणीवेळी `del(seed)` अॅटॉमिकपणे ट्रिगर होऊन seed वापरले जाते; पडताळणीनंतर seed रद्द केले जाते
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

स्वतंत्र फंक्शन वापरून हिट क्षेत्र निष्कर्षित करा किंवा एक फेरीचे चॅलेंज तयार करा:

```moonbit
// केवळ तपासणीचे निर्देशांक निष्कर्षित करा; प्रतिमा रेंडर करू नका
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// निर्दिष्ट फेरीचे परस्परक्रियात्मक आकार आणि गतिशील WebP स्वतंत्रपणे रेंडर करा
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## इंटरफेसचे विवरण

### असिंक्रोनस स्टोरेज करार

- `Store`: कोरुटीन-आधारित असिंक्रोनस, एकदा-च चॅलेंज-स्थिती संग्रहणाचे वैशिष्ट्य; यात `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed आणि सेकंद-स्तरीय समाप्ति-अवधी लिहिणे) तसेच `async fn del(Self, Bytes) -> Bool` (seed अॅटॉमिकपणे हटवून ते वैध होते की नाही परत करणे) यांचा समावेश आहे
- `MemStore(max_entries?, now_ms?)`: मेमरी-मॅप्ड `Store` ची संदर्भ अंमलबजावणी; कमाल एंट्री मर्यादा आणि सानुकूल क्लॉक कॉलबॅकला समर्थन देते

### निर्मिती आणि तपासणी प्रवेशबिंदू

- `Config` / `Config::default()`: कॅनव्हासची रुंदी-उंची, एन्कोडिंग गुणवत्ता, समाप्ति-अवधी, फेरींची संख्या आणि हिट सहिष्णुता कॉन्फिगर करते
- `create_challenge(cfg, salt, seed)`: I/O-विना शुद्ध फंक्शन; सर्व फेरींचा समावेश असलेला `Challenge` तयार करते
- `verify_clicks(cfg, salt, seed, clicks)`: I/O-विना शुद्ध फंक्शन; शून्य अतिरिक्त आवंटनात क्लिकचे निर्देशांक आणि वर्तुळाकार हिट स्थिती तपासते
- `Captcha(store, salt, config?)`: डिप्लॉयमेंट सॉल्ट `salt`, ऐच्छिक `Config` आणि स्टोरेज बॅकएंडशी बांधून पॅरामीटर तपासतो
- `Captcha::create_with_seed(seed)`: असिंक्रोनसपणे `Challenge` तयार करून `put(seed, ttl_s~)` द्वारे ते `store` मध्ये लिहितो
- `Captcha::verify(seed, clicks)`: अॅटॉमिक `del(seed)` कंझ्युम्शन ट्रिगर करून क्लिकचे निर्देशांक तपासतो
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: निश्चित लेआउट अल्गोरिदमनुसार सर्व `Target` (केंद्रबिंदू आणि हिट त्रिज्या) परत करून निर्देशांक हिट झाले आहे की नाही ते निर्धारित करतो
- `generate_round(cfg, salt, seed, round_idx)`: एका फेरीची `Round` प्रतिमा आणि SVG संकेत स्वतंत्रपणे रेंडर करतो

### स्थिरांक आणि त्रुटी

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: सॉल्ट लांबी, seed लांबी, डीफॉल्ट वैधता-अवधी, डीफॉल्ट कमाल कॅश केलेल्या seed संख्या आणि कमाल फेरींची मर्यादा
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; `message()` मेथड उपलब्ध आहे

## आर्किटेक्चर डिझाइन

- निश्चित क्रिप्टोग्राफिक डेरिव्हेशन: [blake3](https://github.com/anydb-run/api/tree/main/blake3) चा `hash_uint64_block` वापरून स्केलर रजिस्टरमध्ये शून्य आवंटनात seed डेरिव्हेट केले जाते; `WyRand` सोबत मिळून सर्व बॅकएंडमध्ये हिट निर्देशांकांची सुसंगतता सुनिश्चित होते
- दिव्याकाश पार्श्वभूमी आणि कणांचे बॅच प्रक्रिया: कणांच्या वितरणासाठी संरचना-अॅरेमध्ये साइन-कोसाइन फेज घटक पूर्वगणना केले जातात. Native बॅकएंड C/SIMD विस्ताराद्वारे ARM64 NEON आणि x86_64 AVX2 वर दिव्याकाश चित्रण तसेच ब्रांच-रहित प्रकाश-डागांचे अॅलियासिंग गतीवर्धित करतो; उर्वरित बॅकएंड स्केलर किंवा SWAR पथ चालवतात आणि एनव्हलप बॉक्सनुसार अदृश्य क्षेत्रे वगळतात

## कार्यक्षमता मूल्यांकन

${ ./bench.md }

बेंचमार्क प्रोग्राम आणि वेळ-विश्लेषण कॉन्फिगरेशनसाठी [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) पाहा.
