# hix/captcha

`hix` RPC सर्वर-साइड के लिए क्लिक-चयन कैप्चा मिडलवेयर और वायर प्रोटोकॉल एनकैप्सुलेशन।

HTTP रूटिंग मिडलवेयर माउंट करने के बाद स्वचालित रूप से `POST /captcha` पर प्रश्न भेजता है, और जब RPC हैंडलिंग फ़ंक्शन `extract_captcha` को कॉल करता है, तो बैच अनुरोध के एक्सटेंशन पेलोड से उपयोगकर्ता के क्लिक कोऑर्डिनेट्स डिकोड करता है, अंतर्निहित सत्यापन को कॉल करता है, और विफलता या अनुपस्थिति पर स्वचालित रूप से नया प्रश्न और `Captcha` स्टेटस फ़्रेम भेजता है।

अंतर्निहित कण-आधारित कैप्चा इंजन के लिए [captcha](https://github.com/anydb-run/api/tree/main/captcha) देखें; Valkey/Redis पर आधारित स्टेटलेस सीड स्टोरेज के लिए [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) देखें।

## उपयोग का उदाहरण

`moon.pkg` में शामिल करें:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

कैप्चा मिडलवेयर माउंट करें और सुरक्षित RPC एंडपॉइंट पर सत्यापन निकालें:

```moonbit
// अंतर्निहित कैप्चा इंस्टेंस को इनिशियलाइज़ करें और मिडलवेयर माउंट करें (डिफ़ॉल्ट रूप से POST /captcha पर सुनता है)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// जिन RPC इंटरफ़ेस में मानव-मशीन सत्यापन आवश्यक है, उनके अंदर एक्सट्रैक्टर को कॉल करें
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## इंटरफ़ेस विवरण

### मिडलवेयर और एक्सट्रैक्टर

- `DEFAULT_CAPTCHA_PATH`: डिफ़ॉल्ट चैलेंज जनरेशन रूट पाथ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: क्लिक उत्तर एक्सटेंशन पेलोड के लिए अधिकतम अनुमत बाइट्स
- `CaptchaLayer(cap, path?)`: `@srv.Layer` को लागू करता है, `POST <path>` को इंटरसेप्ट करके `icode` कोडेड चैलेंज लौटाता है और `Cache-Control: no-store` सेट करता है, साथ ही डाउनस्ट्रीम RPC के लिए सत्यापन बैकएंड इंजेक्ट करता है
- `Captcha()`: कैप्चा पास मार्कर प्रकार
- `extract_captcha(ctx)`: `ctx.captcha_answer()` से क्लिक उत्तर डिकोड करके सत्यापित करता है (समान बैच में केवल एक बार सत्यापन); यदि उत्तर अनुपस्थित है या सत्यापन विफल है, तो नया चैलेंज बनाता है और कोडेड पेलोड के साथ `Status(Captcha, ...)` थ्रो करता है

### वायर प्रोटोकॉल और एन्कोडिंग सहायता

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: 16-बाइट फ़िक्स्ड-लेंथ कैप्चा सीड पैकेजिंग प्रकार
- `WireKind` / `WireRound` / `WireChallenge`: फ्रंटएंड `Captcha.hix` के साथ संरेखित चैलेंज वायर प्रोटोकॉल स्ट्रक्चर, जो `icode_encode()` और `icode_decode(bytes, limit?)` का समर्थन करते हैं
- `ClickAnswer`: फ्रंटएंड द्वारा सबमिट किया गया उत्तर स्ट्रक्चर, जिसमें `seed` और `clicks` कोऑर्डिनेट ऐरे शामिल हैं
- `encode_challenge(ch)`: `@captcha.Challenge` को `WireChallenge` में परिवर्तित करके बाइट्स में एन्कोड करता है
- `decode_click_answer(bytes)`: क्लाइंट उत्तर को डिकोड करके `(seed, Array[@captcha.Click])` लौटाता है
