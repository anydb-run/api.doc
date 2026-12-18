# hix/captcha

`hix` RPC सर्व्हरसाठी क्लिक-आधारित कॅप्चा मिडलवेअर आणि वायर प्रोटोकॉल आवरण।

HTTP रूटिंग मिडलवेअर माउंट केल्यानंतर `POST /captcha` वरील प्रश्न स्वयंचलितपणे पाठवले जातात, आणि RPC प्रक्रिया फंक्शन `extract_captcha` कॉल करताना बॅच विनंतीच्या एक्सटेंशन पेलोडमधून वापरकर्त्याचे क्लिक निर्देशांक डिकोड केले जातात, अंतर्निहित पडताळणी केली जाते, आणि अयशस्वी किंवा अनुपस्थित असल्यास स्वयंचलितपणे नवीन प्रश्न व `Captcha` स्थिती-फ्रेम पाठवला जातो।

अंतर्निहित कण-कॅप्चा इंजिनासाठी [captcha](https://github.com/anydb-run/api/tree/main/captcha) पाहा; Valkey/Redis वर आधारित स्टेटलेस सीड स्टोरेजसाठी [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) पाहा।

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

कॅप्चा मिडलवेअर माउंट करा आणि संरक्षित RPC एंडपॉइंटवर पडताळणीसाठी एक्सट्रॅक्ट करा:

```moonbit
// अंतर्निहित कॅप्चा इन्स्टन्स इनिशियलाइझ करा आणि मिडलवेअर माउंट करा (डीफॉल्टने POST /captcha वर लिसन करते)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// मानव-यंत्र पडताळणी आवश्यक असलेल्या RPC इंटरफेसमध्ये एक्सट्रॅक्टर कॉल करा
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## इंटरफेसचे विवरण

### मिडलवेअर आणि एक्सट्रॅक्टर

- `DEFAULT_CAPTCHA_PATH`: डीफॉल्ट चॅलेंज-जनन रूट पाथ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: क्लिक उत्तराच्या एक्सटेंशन पेलोडसाठी कमाल अनुमत बाइट्स
- `CaptchaLayer(cap, path?)`: `@srv.Layer` अंमलबजावणी करते; `POST <path>` इंटरसेप्ट करून `icode` एन्कोड केलेले चॅलेंज परत करते आणि `Cache-Control: no-store` सेट करते, तसेच डाउनस्ट्रीम RPC साठी पडताळणी बॅकएंड इन्जेक्ट करते
- `Captcha()`: कॅप्चा उत्तीर्ण झाल्याचे दर्शविणारा टाइप
- `extract_captcha(ctx)`: `ctx.captcha_answer()` मधून क्लिक उत्तर डिकोड करून पडताळणी करते (समान बॅचमध्ये केवळ एकदाच पडताळणी केली जाते); अनुपस्थित किंवा पडताळणी अयशस्वी असल्यास नवीन चॅलेंज तयार करून एन्कोड केलेला पेलोड असलेला `Status(Captcha, ...)` थ्रो करते

### वायर प्रोटोकॉल आणि एन्कोडिंग साहाय्यक

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: 16 बाइट्सच्या निश्चित लांबीच्या कॅप्चा सीडच्या पॅकेजिंग टाइप
- `WireKind` / `WireRound` / `WireChallenge`: फ्रंटएंडमधील `Captcha.hix` शी जुळणाऱ्या चॅलेंज वायर प्रोटोकॉल स्ट्रक्चर; `icode_encode()` आणि `icode_decode(bytes, limit?)` समर्थित करते
- `ClickAnswer`: फ्रंटएंडद्वारे सबमिट केलेले उत्तराचे स्ट्रक्चर, ज्यामध्ये `seed` आणि `clicks` निर्देशांक-अॅरे असते
- `encode_challenge(ch)`: `@captcha.Challenge` ला `WireChallenge` मध्ये रूपांतरित करून बाइट्समध्ये एन्कोड करते
- `decode_click_answer(bytes)`: क्लायंटचे उत्तर डिकोड करून `(seed, Array[@captcha.Click])` परत करते
