# hix/wire

`hix` RPC बाइनरी लाइन प्रोटोकॉल परिभाषा और ज़ीरो-कॉपी फ़्रेम एन्कोडिंग-डिकोडिंग लाइब्रेरी।

क्लाइंट के बैच अनुरोध `CallLi` (`icode` एन्कोडिंग) और सर्वर के स्ट्रीमिंग प्रतिक्रिया फ़्रेम `Frame` के लाइन फ़ॉर्मेट को परिभाषित करता है; इसमें बिना चिह्न वाले वेरिएबल-लेंथ पूर्णांक LEB128 की एन्कोडिंग-डिकोडिंग, स्टेट एन्यूम मैपिंग और बैचिंग सीमा सत्यापन अंतर्निहित हैं।

रनटाइम शेड्यूलिंग का कार्यान्वयन [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) में देखें।

## उपयोग का उदाहरण

`moon.pkg` में इसे शामिल करें:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

बैच अनुरोध का निर्माण, सत्यापन और प्रतिक्रिया फ़्रेम की एन्कोडिंग-डिकोडिंग:

```moonbit
// विस्तारित डेटा वाले बैच कॉल का निर्माण और सीमा का सत्यापन
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// एन्कोड करें और प्रतिक्रिया फ़्रेमों को स्ट्रीमिंग तरीके से ट्रैवर्स करें
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## इंटरफ़ेस विवरण

### बैच अनुरोध और विस्तार

- `CallLi(id_li, func_li, arg_li, extra_li?)`: एक HTTP अनुरोध में साथ ले जाया जाने वाला बैच कॉल विवरण; `icode_encode()`, `icode_decode(bytes, limit?)` और `check(batch_limit?, max_arg_len?, max_body_len?)` के माध्यम से पैरामीटर की वैधता सत्यापन का समर्थन करता है
- `CallExtra(ExtraKind, Bytes)`: पूरे बैच अनुरोध के साथ जोड़ा जाने वाला अतिरिक्त पेलोड; इसके फ़ील्ड `kind` और `data` हैं
- `ExtraKind`: विस्तार प्रकार का एन्यूम; वर्तमान में `CaptchaAnswer` और `to_byte()` रूपांतरण विधि प्रदान करता है
- `EXTRA_CAPTCHA_ANSWER`: कैप्चा उत्तर विस्तार प्रकार का बाइट स्थिरांक
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: प्रति बैच कॉल की अधिकतम सीमा, प्रति पैरामीटर की अधिकतम लंबाई और कुल अनुरोध पेलोड की अधिकतम सीमा के डिफ़ॉल्ट मान

### प्रतिक्रिया फ़्रेम और स्टेट मशीन

- `Frame(call_id, state, payload)`: एकल RPC प्रतिक्रिया फ़्रेम की संरचना; फ़ॉर्मेट `varint(call_id) | state(1B) | varint(len) | payload` है
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` में एन्कोड करता है या सीधे `@buf.ByteBuf` में जोड़ता है
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: निर्दिष्ट ऑफ़सेट से एक फ़्रेम को डिकोड करता है या ज़ीरो-कॉपी पेलोड स्लाइस को डिकोड करता है, और अगले फ़्रेम का ऑफ़सेट लौटाता है
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: सभी प्रतिक्रिया फ़्रेमों को डिकोड करता है या प्रति-फ़्रेम कॉलबैक के साथ ट्रैवर्स करता है (यदि कॉलबैक `false` लौटाता है तो प्रक्रिया पहले ही समाप्त हो जाती है)
- `State`: फ़्रेम स्टेट का एन्यूम; इसमें `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` शामिल हैं; `to_byte()`, `from_byte(b)` और `is_terminal()` प्रदान करता है
- `FrameError`: फ़्रेम डिकोडिंग त्रुटि का प्रकार; इसमें `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` और `message()` शामिल हैं
