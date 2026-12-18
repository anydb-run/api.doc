# hix/captcha

`hix` RPC सर्भरका लागि क्लिक-आधारित क्याप्चा मिडलवेयर र वायर प्रोटोकल संरचना।

HTTP राउटिङ मिडलवेयर माउन्ट गरेपछि `POST /captcha` मार्फत प्रश्न स्वतः पठाइन्छ। RPC प्रोसेसिङ फलनले `extract_captcha` कल गर्दा बल्क अनुरोधको एक्सटेन्सन पेलोडबाट प्रयोगकर्ताका क्लिक निर्देशाङ्क डिकोड गरिन्छ, अनि तल्लो तहको सत्यापन कल गरिन्छ। सत्यापन असफल वा उत्तर अनुपस्थित भए स्वतः नयाँ प्रश्न र `Captcha` अवस्था-फ्रेम पठाइन्छ।

तल्लो तहको कण-आधारित क्याप्चा इन्जिनका लागि [captcha](https://github.com/anydb-run/api/tree/main/captcha) हेर्नुहोस्। Valkey/Redis मा आधारित स्टेटलेस सीड भण्डारणका लागि [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) हेर्नुहोस्।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

क्याप्चा मिडलवेयर माउन्ट गरी सुरक्षित RPC एन्डपोइन्टमा सत्यापन निकाल्नुहोस्:

```moonbit
// तल्लो तहको क्याप्चा इन्स्टान्स इनिसियलाइज गरी मिडलवेयर माउन्ट गर्नुहोस् (डिफल्ट रूपमा POST /captcha मा सुन्छ)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// मानव-यन्त्र सत्यापन आवश्यक पर्ने RPC इन्टरफेसभित्र एक्सट्र्याक्टर कल गर्नुहोस्
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## इन्टरफेस विवरण

### मिडलवेयर र एक्सट्र्याक्टर

- `DEFAULT_CAPTCHA_PATH`: चुनौती उत्पन्न गर्ने डिफल्ट राउट पाथ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: क्लिक उत्तरको एक्सटेन्सन पेलोडका लागि अधिकतम अनुमति प्राप्त बाइट सङ्ख्या
- `CaptchaLayer(cap, path?)`: `@srv.Layer` कार्यान्वयन गर्छ, `POST <path>` लाई इन्टरसेप्ट गरी `icode` एन्कोड गरिएको चुनौती फिर्ता गर्छ र `Cache-Control: no-store` सेट गर्छ; साथै तल्लो RPC का लागि सत्यापन ब्याकएन्ड समावेश गर्छ
- `Captcha()`: क्याप्चा पारित भएको जनाउने टाइप
- `extract_captcha(ctx)`: `ctx.captcha_answer()` बाट क्लिक उत्तर डिकोड गरी सत्यापन गर्छ (एकै बल्चमा केवल एकपटक सत्यापन गरिन्छ); उत्तर अनुपस्थित वा सत्यापन असफल भए नयाँ चुनौती उत्पन्न गरी एन्कोडेड पेलोडसहित `Status(Captcha, ...)` पठाउँछ

### वायर प्रोटोकल र एन्कोडिङ सहायक

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: निश्चित-लम्बाइको 16-बाइट क्याप्चा सीड प्याकेजिङ टाइप
- `WireKind` / `WireRound` / `WireChallenge`: फ्रन्टएन्डको `Captcha.hix` सँग मेल खाने चुनौती-वायर प्रोटोकल संरचनाहरू, जसले `icode_encode()` र `icode_decode(bytes, limit?)` समर्थन गर्छन्
- `ClickAnswer`: फ्रन्टएन्डद्वारा पठाइएको उत्तर संरचना, जसमा `seed` र `clicks` निर्देशाङ्क ऐरे समावेश छ
- `encode_challenge(ch)`: `@captcha.Challenge` लाई `WireChallenge` मा रूपान्तरण गरी बाइटमा एन्कोड गर्छ
- `decode_click_answer(bytes)`: क्लाइन्टको उत्तर डिकोड गरी `(seed, Array[@captcha.Click])` फिर्ता गर्छ
