# captcha

प्रवाह-प्रकाश कण क्लिक-आधारित कैप्चा जनन और सत्यापन लाइब्रेरी, जो Native, Wasm, Wasm-GC और JS लक्ष्यों का समर्थन एक साथ करती है।

चुनौती इमेज को डायनामिक WebP एनिमेशन के रूप में रेंडर किया जाता है; आंतरिक रूप से यह लॉसी एनिमेशन एन्कोडिंग हेतु [webp](https://github.com/anydb-run/api/tree/main/webp) पर निर्भर करती है, तथा [blake3](https://github.com/anydb-run/api/tree/main/blake3) ज़रिए निर्धारित कुंजी व्युत्पत्ति और WyRand स्यूडो-रैंडम स्ट्रीम के माध्यम से स्टेटलेस हिट क्षेत्रों का Rust कार्यान्वयन से निर्देशांक-दर-निर्देशांक समानता सुनिश्चित की जाती है।

## उपयोग उदाहरण

`moon.pkg` में इसे शामिल करें:

```moonbit
import {
  "anydb/api/captcha",
}
```

कैप्चा जनरेट करें, इंटरैक्टिव संकेत रेंडर करें, और उपयोगकर्ता क्लिक को एसिंक्रोनस रूप से स्थायी-रूप से संग्रहित तथा सत्यापित करें:

```moonbit
// बिना I/O शुद्ध फ़ंक्शन पद्धति (वह परिदृश्य जिसमें होस्ट स्वयं एसिंक्रोनस स्टोरेज का नियंत्रण रखता है)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// होस्ट स्टोरेज में एसिंक्रोनस रूप से लिखता है और सत्यापन के समय seed को परमाणु-रूप से हटाता है, फिर क्लिक निर्देशांकों की जाँच करता है
@captcha.verify_clicks(cfg, salt, seed, clicks)

// एसिंक्रोनस Store पद्धति (कोरूटीन सस्पेंशन द्वारा बैकएंड स्टोरेज से जोड़ का समर्थन)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// चुनौती जनरेट करके उसे एसिंक्रोनस रूप से store में लिखें (ttl_s~ सेकंड-स्तरीय समाप्ति-अवधि के साथ)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips क्रमबद्ध SVG संकेत-चित्र हैं, ch.rounds[0].webp डायनामिक WebP बाइट-स्ट्रीम है

// सत्यापन पर परमाणु del(seed) उपभोग ट्रिगर होता है, सत्यापन के बाद seed रद्द कर दी जाती है
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

स्वतंत्र फ़ंक्शन द्वारा हिट-क्षेत्र व्युत्पन्न करें या एकल-राउंड चुनौती जनरेट करें:

```moonbit
// केवल सत्यापन बिंदु व्युत्पन्न करें, इमेज रेंडरिंग निष्पादित न करें
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// निर्दिष्ट राउंड के इंटरैक्टिव चित्र और डायनामिक WebP को स्वतंत्र रूप से रेंडर करें
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## इंटरफ़ेस विवरण

### एसिंक्रोनस स्टोरेज अनुबंध

- `Store`: कोरूटीन-आधारित एसिंक्रोनस एक-बार-चुनौती-अवस्था स्टोरेज ट्रेट, जिसमें `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed और सेकंड-स्तरीय समाप्ति-अवधि लिखना) तथा `async fn del(Self, Bytes) -> Bool` (परमाणु हटाई और seed की वैधता लौटाना) शामिल हैं
- `MemStore(max_entries?, now_ms?)`: मेमोरी-मैप्ड `Store` का संदर्भ कार्यान्वयन, जो अधिकतम एंट्री सीमा और कस्टम क्लॉक कॉलबैक का समर्थन करता है

### जनन एवं सत्यापन प्रवेश-बिंदु

- `Config` / `Config::default()`: कैनवास चौड़ाई-ऊँचाई, एन्कोडिंग गुणवत्ता, समाप्ति-अवधि, राउंड संख्या और हिट-सहिष्णुता का कॉन्फ़िगेशन
- `create_challenge(cfg, salt, seed)`: बिना I/O शुद्ध फ़ंक्शन, जो सभी राउंड समेटे हुए `Challenge` जनरेट करता है
- `verify_clicks(cfg, salt, seed, clicks)`: बिना I/O शुद्ध फ़ंक्शन, जो अतिरिक्त आवंटन शून्य रखते हुए क्लिक निर्देशांक और वृत्त-क्षेत्र हिट-अवस्था का सत्यापन करता है
- `Captcha(store, salt, config?)`: डिप्लॉयमेंट सॉल्ट `salt`, वैकल्पिक कॉन्फ़िग `Config` और स्टोरेज बैकएंड को बाइंड करता है तथा पैरामीटरों का सत्यापन करता है
- `Captcha::create_with_seed(seed)`: एसिंक्रोनस रूप से `Challenge` जनरेट करता है और `put(seed, ttl_s~)` के माध्यम से `store` में लिखता है
- `Captcha::verify(seed, clicks)`: परमाणु `del(seed)` उपभोग कॉल ट्रिगर करता है और क्लिक निर्देशांकों का सत्यापन करता है
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: निर्धारित लेआउट एल्गोरिदम के अनुसार सभी `Target` (केंद्र-बिंदु और हिट-त्रिज्या) लौटाता है तथा निर्देशांक के हिट होने की पुष्टि करता है
- `generate_round(cfg, salt, seed, round_idx)`: एकल राउंड की `Round` इमेज और SVG संकेत को स्वतंत्र रूप से रेंडर करता है

### स्थिरांक एवं त्रुटियाँ

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: सॉल्ट, seed, डिफ़ॉल्ट समाप्ति-अवधि, डिफ़ॉल्ट अधिकतम कैश-सीड संख्या और अधिकतम राउंड सीमाएँ
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; `message()` विधि उपलब्ध कराता है

## आर्किटेक्चर डिज़ाइन

- निर्धारित क्रिप्टोग्राफ़िक व्युत्पत्ति: [blake3](https://github.com/anydb-run/api/tree/main/blake3) का `hash_uint64_block` स्केलर रजिस्टर में शून्य-अवंटन से seed व्युत्पन्न करता है, और `WyRand` के साथ मिलकर विभिन्न बैकएंड पर हिट-निर्देशांक की समानता सुनिश्चित करता है
- स्काईलाइट बैकग्राउंड एवं कण बैचिंग: कण-वितरण हेतु संरचना-एरे से साइन-कोसाइन फेज़-घटकों की पूर्व-गणना की जाती है; Native बैकएंड C/SIMD एक्सटेंशन द्वारा ARM64 NEON और x86_64 AVX2 पर स्काईलाइट ड्रॉइंग तथा बिना-ब्रांच लाइट-स्पॉट एलियासिंग को तेज़ करता है, शेष बैकएंड स्केलर या SWAR पाथ चलाते हैं और एनवेलॉप-बॉक्स द्वारा अदृश्य क्षेत्र को हटाते हैं

## प्रदर्शन मूल्यांकन

${ ./bench.md }

बेंचमार्क प्रोग्राम और समय-विश्लेषण कॉन्फ़िगरेशन के लिए [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) देखें।
