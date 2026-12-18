# captcha

प्रकाश-कण क्लिक क्याप्चा जनन र सत्यापन लाइब्रेरी; Native, Wasm, Wasm-GC र JS लक्ष्यहरू सबै समर्थन गर्छ।

चुनौती छवि गतिशील WebP एनिमेसनमा रेन्डर हुन्छ; आन्तरिक रूपमा [webp](https://github.com/anydb-run/api/tree/main/webp) मा निर्भर गरी हानिकारक एनिमेसन एन्कोडिङ पूरा गरिन्छ, र [blake3](https://github.com/anydb-run/api/tree/main/blake3) निश्चित कुञ्जी व्युत्पत्ति तथा WyRand छद्म-यादृच्छिक प्रवाहद्वारा अवस्था-रहित टकराव क्षेत्रहरू Rust कार्यान्वयनसँग निर्देशाङ्क-दर-निर्देशाङ्क मिल्ने सुनिश्चित गरिन्छ।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/captcha",
}
```

क्याप्चा जनन, अन्तरक्रियात्मक सङ्केत रेन्डरिङ र प्रयोगकर्ता क्लिकको एसिङ्क्रोनस स्थायीकरण तथा सत्यापन:

```moonbit
// I/O रहित शुद्ध फलन विधि (होस्टले आफैँ एसिङ्क्रोनस भण्डारण नियन्त्रण गर्ने अवस्थाका लागि उपयुक्त)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// होस्टले एसिङ्क्रोनस रूपमा भण्डारणमा लेख्छ र सत्यापनका बेला seed लाई परमाणु रूपमा हटाएर क्लिक निर्देशाङ्कहरू मेल खान्छ
@captcha.verify_clicks(cfg, salt, seed, clicks)

// एसिङ्क्रोनस Store विधि (कोरुटिन निलेर पछाडिको भण्डारणसँग जोड्न समर्थन गर्छ)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// चुनौती जनन गरी एसिङ्क्रोनस रूपमा store मा लेख्नुहोस् (ttl_s~ सेकेन्ड-स्तरीय समाप्ति समयसहित)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips क्रमबद्ध SVG सङ्केतात्मक आकृतिहरू हुन्, ch.rounds[0].webp गतिशील WebP बाइटस्ट्रिम हो

// सत्यापनका बेला परमाणु del(seed) उपभोग सुरु हुन्छ, सत्यापनपछि seed रद्द गरिन्छ
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

स्वतन्त्र फलन प्रयोग गरी टकराव क्षेत्र निकाल्नुहोस् वा एउटा चरणको चुनौती जनन गर्नुहोस्:

```moonbit
// केवल सत्यापन बिन्दुहरू निकाल्ने, छवि रेन्डरिङ गर्ने होइन
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// निर्दिष्ट चरणका अन्तरक्रियात्मक आकृति र गतिशील WebP स्वतन्त्र रूपमा रेन्डर गर्छ
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## इन्टरफेस विवरण

### एसिङ्क्रोनस भण्डारण करार

- `Store`: कोरुटिन-आधारित एसिङ्क्रोनस एकपटकको चुनौती अवस्था भण्डारण विशेषता, जसमा `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed र सेकेन्ड-स्तरीय समाप्ति समय लेख्ने) र `async fn del(Self, Bytes) -> Bool` (परमाणु रूपमा हटाएर seed मान्य थियो कि थिएन भनी फिर्ता गर्ने) समावेश छ
- `MemStore(max_entries?, now_ms?)`: मेमोरी-म्याप गरिएको `Store` को सन्दर्भ कार्यान्वयन, अधिकतम एन्ट्री सीमा र अनुकूलित घडी कलब्याक समर्थन गर्छ

### जनन र सत्यापन प्रवेशबिन्दु

- `Config` / `Config::default()`: क्यानभास चौडाइ–उचाइ, एन्कोडिङ गुणस्तर, समाप्ति समय, चरण सङ्ख्या र टकराव सहनशीलता कन्फिगर गर्छ
- `create_challenge(cfg, salt, seed)`: I/O रहित शुद्ध फलन, सबै चरण समावेश भएको `Challenge` जनन गर्छ
- `verify_clicks(cfg, salt, seed, clicks)`: I/O रहित शुद्ध फलन, थप आवंटनबिना क्लिक निर्देशाङ्क र वृत्त क्षेत्र टकराव अवस्था सत्यापन गर्छ
- `Captcha(store, salt, config?)`: परिचालन salt `salt`, वैकल्पिक कन्फिग `Config` र भण्डारण ब्याकएन्ड बाँधेर प्यारामिटरहरू सत्यापन गर्छ
- `Captcha::create_with_seed(seed)`: एसिङ्क्रोनस रूपमा `Challenge` जनन गरी `put(seed, ttl_s~)` मार्फत `store` मा लेख्छ
- `Captcha::verify(seed, clicks)`: परमाणु `del(seed)` उपभोग कल सुरु गरी क्लिक निर्देशाङ्कहरू सत्यापन गर्छ
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: निश्चित लेआउट एल्गोरिदमअनुसार सबै `Target` (केन्द्र र टकराव त्रिज्या) फिर्ता गर्छ र निर्देशाङ्क टकराव भयो कि भएन भनी निर्धारण गर्छ
- `generate_round(cfg, salt, seed, round_idx)`: एउटा चरणको `Round` छवि र SVG सङ्केत स्वतन्त्र रूपमा रेन्डर गर्छ

### स्थिराङ्क र त्रुटिहरू

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: salt, seed, डिफल्ट वैधताकाल, डिफल्ट अधिकतम क्यास seed सङ्ख्या र अधिकतम चरण सङ्ख्याको प्रतिबन्ध
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`; `message()` मेथड उपलब्ध गराउँछ

## संरचना डिजाइन

- निश्चित क्रिप्टोग्राफिक व्युत्पत्ति: [blake3](https://github.com/anydb-run/api/tree/main/blake3) को `hash_uint64_block` प्रयोग गरी स्केलर रजिस्टरभित्र शून्य-आवंटनमा seed व्युत्पन्न गरिन्छ; `WyRand` सँग मिलेर विभिन्न ब्याकएन्डमा टकराव निर्देशाङ्कहरू मिल्ने सुनिश्चित गर्छ
- आकाश-प्रकाश पृष्ठभूमि र कण ब्याच प्रक्रिया: कण वितरणका लागि संरचना-समुच्चय प्रयोग गरी अघि नै साइन–कोसाइन फेज घटकहरू तयार गरिन्छ। Native ब्याकएन्डले C/SIMD विस्तारमार्फत ARM64 NEON र x86_64 AVX2 को आकाश-प्रकाश चित्रण तथा शाखा-रहित प्रकाश-धब्बा एलियासिङ त्वरित गर्छ; बाँकी ब्याकएन्डहरूले स्केलर वा SWAR पथ चलाउँछन् र एनभलप बक्सअनुसार अदृश्य क्षेत्रहरू हटाउँछन्

## प्रदर्शन मूल्याङ्कन

${ ./bench.md }

बेन्चमार्क प्रोग्राम र समय-विश्लेषण कन्फिगरेसनका लागि [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) हेर्नुहोस्।
