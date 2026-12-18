# hix/wire

`hix` RPC बाइनरी लाइन प्रोटोकलको परिभाषा र ज़ीरो-कपी फ्रेम एन्कोड/डिकोड लाइब्रेरी।

क्लाइन्ट ब्याच अनुरोध `CallLi`（`icode` एन्कोडिङ）र सर्भर स्ट्रिमिङ प्रतिक्रिया फ्रेम `Frame` को लाइन फर्म्याट परिभाषित गर्छ; आंतरिक रूपमा अनसाइन्ड भेरिएबल-लेन्थ पूर्णाङ्क LEB128 एन्कोड/डिकोड, स्टेट एन्युमेरेसन म्यापिङ र ब्याच सीमा जाँच समावेश छ।

रनटाइम शेड्युलिङ कार्यान्वयनका लागि [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) हेर्नुहोस्।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

ब्याच अनुरोध जाँच निर्माण र प्रतिक्रिया फ्रेम एन्कोड/डिकोड गर्नुहोस्:

```moonbit
// विस्तारित डेटासहितको ब्याच कल निर्माण र सीमा जाँच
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

// एन्कोड र प्रतिक्रिया फ्रेमहरू स्ट्रिमिङ रूपमा पार गर्ने
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## इन्टरफेस विवरण

### ब्याच अनुरोध र विस्तार

- `CallLi(id_li, func_li, arg_li, extra_li?)`: एउटै HTTP अनुरोधमा बोकिने ब्याच कल विवरण; `icode_encode()`, `icode_decode(bytes, limit?)` र `check(batch_limit?, max_arg_len?, max_body_len?)` मार्फत प्यारामिटर वैधता जाँच समर्थन गर्छ
- `CallExtra(ExtraKind, Bytes)`: सम्पूर्ण ब्याच अनुरोधसँग जोडिने विस्तारित पेलोड; क्षेत्रहरू `kind` र `data`
- `ExtraKind`: विस्तार प्रकारको एन्युमेरेसन; हाल `CaptchaAnswer` र `to_byte()` रूपान्तरण विधि उपलब्ध छ
- `EXTRA_CAPTCHA_ANSWER`: क्याप्चा उत्तर विस्तार प्रकारको बाइट स्थिराङ्क
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: डिफल्ट प्रति-ब्याच कल सीमा, प्रति-प्यारामिटर लम्बाइ सीमा र कुल अनुरोध पेलोड सीमा

### प्रतिक्रिया फ्रेम र स्टेट मेसिन

- `Frame(call_id, state, payload)`: एउटा RPC प्रतिक्रिया फ्रेम संरचना, फर्म्याट `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` मा एन्कोड गर्ने वा सिधै `@buf.ByteBuf` मा थपेर लेख्ने
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: निर्दिष्ट अफसेटबाट एउटा फ्रेम डिकोड गर्ने वा ज़ीरो-कपी पेलोड स्लाइस लिन; अर्को फ्रेमको अफसेट फिर्ता गर्छ
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: सबै प्रतिक्रिया फ्रेम डिकोड गर्ने वा फ्रेमअनुसार कलब्याक मार्फत पार गर्ने (कलब्याकले `false` फिर्ता गर्दा अघिल्लोपै समाप्त)
- `State`: फ्रेम स्टेट एन्युमेरेसन, जसमा `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` समावेश छन्; `to_byte()`, `from_byte(b)` र `is_terminal()` उपलब्ध
- `FrameError`: फ्रेम डिकोडिङ त्रुटि प्रकार, जसमा `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` र `message()` समावेश छन्
