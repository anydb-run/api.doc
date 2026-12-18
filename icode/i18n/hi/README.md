# anydb/icode

Native (LLVM) व Wasm-GC — इन दोनों लक्ष्यों के लिए MoonBit का कॉलम-आधारित बाइनरी सीरीलाइज़ेशन और डीसीरीलाइज़ेशन लाइब्रेरी, जो Rust संस्करण `icode` तथा JS संस्करण `@i18n.site/icode` के साथ लीटल-एंडियन वायर प्रोटोकॉल पर बाइट-दर-बाइट संगतता बनाए रखती है।

एक ही प्रकार के फील्ड्स को कॉलम-वार पुनर्संगठित करके बिट संपीड़न, PFOR अउटलायर पंचिंग, स्ट्रिंग सेगमेंटेड डिक्शनरी तथा v128 SIMD / स्केलर चैनल का प्रयोग उच्च थ्रूपुट और न्यून एनकोडिंग आकार दोनों का संतुलन बनाता है।

## इंस्टॉलेशन और कॉन्फ़िगरेशन

प्रोजेक्ट में रनटाइम डिपेंडेंसी जोड़ें और कोड जनरेशन कमांड-लाइन टूल इंस्टॉल करें:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

जहाँ एन्कोडिंग/डिकोडिंग की आवश्यकता है उस पैकेज डायरेक्टरी में `moon.pkg` कॉन्फ़िगर करें (MoonBit के बाहरी टूल प्रॉपर्टी नेमस्पेस `#icode.*` का उपयोग, कंपाइलर शून्य चेतावनी, किसी भी अलर्ट को बंद करने की आवश्यकता नहीं):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## त्वरित प्रारंभ

स्ट्रक्चर या एन्यूम पर `#icode._` लेबल लगाएँ (या अलग से `#icode.encode` / `#icode.decode` लेबल लगाएँ):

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

`icode-gen` चलाकर उसी डायरेक्टरी में `*.icode.mbt` एनकोडिंग/डीकोडिंग कोड जनरेट करें (CI वैलिडेशन मोड में `icode-gen --check` उपयोग करें):

```bash
icode-gen
icode-gen --check
```

बिज़नेस कोड में सीधे सीरीलाइज़ या डीसीरीलाइज़ करें:

```moonbit
// सीधे एनकोडिंग और डीकोडिंग
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// आउटपुट बफ़र का पुनः उपयोग करके मेमोरी अलोकेशन कम करें
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// कस्टम डिकोडिंग लंबाई सीमा (दुर्दशापूर्ण विकृत इनपुट से सुरक्षा)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## मॉड्यूल संरचना

- `anydb/icode/lib`: प्रमुख कलम-आधारित बाइनरी रनटाइम (`Encode`, `Decode`, `Out`, `IcodeError`, SIMD और स्केलर संपीडन डिकोडर)
- `anydb/icode/ast`: `moonbitlang/parser` पर आधारित `#icode.*` सिंटैक्स पार्सिंग और कोड जनरेटर लाइब्रेरी
- `anydb/icode/icode-gen`: स्वतंत्र निष्पादन योग्य कोड जनरेटर टूल `icode-gen`, स्रोत कोड का स्कैन करके `*.icode.mbt` बनाता है

## प्रदर्शन मूल्यांकन

`log`, `mesh`, `minecraft_savedata`, `mk48` चार आधारभूत समूहों पर, Native (Apple M2 Max) और Wasm-GC (moonrun release) में आधिकारिक `moonbitlang/protobuf` और `@json` की तुलना:

- `moonbitlang/protobuf` की तुलना में: डुअल-टारगेट सीरियलाइज़ेशन ज्यामितीय औसत थ्रूपुट 16.5x वृद्धि (Native 31.0x, Wasm-GC 8.8x), डीसीरियलाइज़ेशन 10.8x वृद्धि (Native 8.9x, Wasm-GC 13.0x), मूल आकार 57.5% कमी
- `core/json` की तुलना में: डुअल-टारगेट सीरियलाइज़ेशन ज्यामितीय औसत थ्रूपुट 23.6x वृद्धि (Native 33.1x, Wasm-GC 16.8x), डीसीरियलाइज़ेशन 28.8x वृद्धि (Native 26.7x, Wasm-GC 31.1x), मूल आकार 87.6% कमी

![MoonBit सीरियलाइज़ेशन और डीसीरियलाइज़ेशन थ्रूपुट तुलना (Native और Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit एन्कोडिंग आकार तुलना (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
