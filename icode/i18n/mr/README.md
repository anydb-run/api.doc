# anydb/icode

Native (LLVM) आणि Wasm-GC या दुहेरी लक्ष्यांसाठी MoonBit कॉलम-आधारित बायनरी सिय्रियलायझेशन व डीसिय्रियलायझेशन लायब्रेरी, जी Rust वर्जन `icode` आणि JS वर्जन `@i18n.site/icode` यांच्याशी लीट-एंडियन वयरी प्रोटोकॉलनुसार बायट-दर-बायट संगत आहे.

समान प्रकारच्या फील्ड्सना कॉलमनुसार पुनर्रचित केले जाते; बिट कंप्रेसन, PFOR आउलायर रिकव्हरी, स्ट्रिंग सेगमेंटेड डायक्शनरी आणि v128 SIMD / स्केलर चॅनेल यांचे समावेश करून उच्च थ्रुटपुट आणि कमी एन्कोडिंग आकार या दोन्हींचा ध्यानी घेण्यात आला आहे.

## स्थापन व कॉन्फिगरेशन

प्रकल्पात रनटाइम अवलंबित्व जोडा आणि कोड-जनरेशन कमांड-लाइन टूल इन्स्टॉल करा:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ज्या पॅकेज डायरेक्टरीमध्ये एन्कोडिंग-डिकोडिंग करण्याची आवश्यकता आहे, तिथे `moon.pkg` कॉन्फिगर करा (MoonBit बाह्य टूल अॅट्रिब्युट नेमस्पेस `#icode.*` वापरून; कम्पायलरमधून शून्य इशारे, कोणतेही इशारे बंद करण्याची गरज नाही):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## बरे झाले

स्ट्रक्चर किंवा एन्युमवर `#icode._` लेबल लावा (किंवा स्वतंत्रपणे `#icode.encode` / `#icode.decode` लेबल लावा):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

`icode-gen` चालवून त्याच डायरेक्टरीमधील `*.icode.mbt` एन्कोडिंग/डीकोडिंग कोड जनरेट करा (CI वैधता तपासणी मोडसाठी `icode-gen --check` वापरा):

```bash
icode-gen
icode-gen --check
```

ब्युझनेस कोडमध्ये थेट सिय्रियलायझ किंवा डीसिय्रियलायझ करा:

```moonbit
// थेट एन्कोडिंग आणि डीकोडिंग
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// आउटपुट बफर पुनर्वापर करून मेमरी अलोकेशन कमी करा
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// कस्टम डीकोडिंग लांबी मर्यादा (दुर्लभ वींचट इनपुटपासून बचाव)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## मॉड्यूल रचना

- `anydb/icode/lib`: मध्यमका कॉलम-आधारित बायनरी रनटाइम (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD व स्केलर कंप्रेस्ड डीकोडर)
- `anydb/icode/ast`: `moonbitlang/parser` वर आधारित `#icode.*` सिंटॅक्स पार्सिंग आणि कोड जनरेशन लायब्ररी
- `anydb/icode/icode-gen`: स्वतंत्र निष्पाद्य कोड-जनरेशन टूल `icode-gen`, स्रोत कोड स्कॅन करून `*.icode.mbt` तयार करते

## परफॉर्मेंस मोजमाप

`log`, `mesh`, `minecraft_savedata`, `mk48` या चार बेंचमार्क संचावर आधारित, Native (Apple M2 Max) आणि Wasm-GC (moonrun release) अखाली अधिकृत `moonbitlang/protobuf` आणि `@json` यांची तुलना:

- `moonbitlang/protobuf` च्या तुलनेत: दुहेरी-टार्गेट सीरियलायझेशनचा भूमितीय सरासरी थ्रूपुट 16.5x वाढला (Native 31.0x, Wasm-GC 8.8x), डीसीरियलायझेशन 10.8x वाढले (Native 8.9x, Wasm-GC 13.0x), मूळ आकार 57.5% कमी झाला
- `core/json` च्या तुलनेत: दुहेरी-टार्गेट सीरियलायझेशनचा भूमितीय सरासरी थ्रूपुट 23.6x वाढला (Native 33.1x, Wasm-GC 16.8x), डीसीरियलायझेशन 28.8x वाढले (Native 26.7x, Wasm-GC 31.1x), मूळ आकार 87.6% कमी झाला

![MoonBit चे सीरियलायझेशन आणि डीसीरियलायझेशन थ्रूपुट संदर्भ (Native आणि Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit एन्कोडिंग आकार तुलना (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
