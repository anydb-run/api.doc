# anydb/icode

Native (LLVM) र Wasm-GC दुवै लक्ष्यका लागि MoonBit को कलमनमुखी बाइनरी सिरियलाइजेसन र डिजिरियलाइजेसन लाइब्रेरी, जुन Rust संस्करण `icode` र JS संस्करण `@i18n.site/icode` सँग लिटिल-एन्डियन रैप्रोटोकलमा बाइट-दर-बाइट अन्तरसञ्चालनीय छ।

समान प्रकारका फिल्डहरूलाई कलमअनुसार पुनर्गठन गरी, बिट कम्प्रेसन, PFOR अपवाद सुधार, स्ट्रिङ खण्डीकरण डिक्सनरी र v128 SIMD / स्केलर च्यानलको समन्वयमार्फत उच्च थ्रुपुट र कम एन्कोडिङ आकार दुवैलाई सन्तुलित गरिन्छ।

## इन्स्टलेसन र कन्फिगरेसन

परियोजनामा रनटाइम निर्भरता थपेर कोड जनरेसन कमान्ड-लाइन उपकरण इन्स्टल गर्नुहोस्:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

एन्कोडिङ र डिकोडिङ आवश्यक पर्ने प्याकेज डाइरेक्टरीमा `moon.pkg` कन्फिगर गर्नुहोस् (MoonBit को बाह्य उपकरण विशेषता नेमस्पेस `#icode.*` प्रयोग गरिन्छ, कम्पाइलरमा कुनै चेतावनी हुँदैन, र कुनै पनि चेतावनी बन्द गर्नु आवश्यक छैन):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## छिटो सुरुवात

स्ट्रक्चर वा इनममा `#icode._` एनोटेशन लगाउनुहोस् (वा `#icode.encode` / `#icode.decode` छुट्टाछुट्टै एनोटेशनका रूपमा लगाउनुहोस्):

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

`icode-gen` चलाएर उही डाइरेक्टरीमा `*.icode.mbt` एन्कोड/डिजिकोड कोड जनरेट गर्नुहोस् (CI सत्यापन मोडका लागि `icode-gen --check` प्रयोग गर्नुहोस्):

```bash
icode-gen
icode-gen --check
```

व्यावसायिक कोडमा सिधै सिरियलाइज वा डिजिरियलाइज गर्नुहोस्:

```moonbit
// सिधै एन्कोड र डिजिकोड
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// मेमोरी एलोकेसन घटाउन आउटपुट बफर पुनःप्रयोग गर्नुहोस्
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// कस्टम डिजिक
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## मोड्युल संरचना

- `anydb/icode/lib`：मुख्य कलम्नात्मक बाइनरी रनटाइम（`Encode`、`Decode`、`Out`、`IcodeError`、SIMD र स्केलर कम्प्रेसन डिकोडरहरू）
- `anydb/icode/ast`: `moonbitlang/parser` मा आधारित `#icode.*` सिन्ट्याक्स पार्सिङ र कोड जेनेरेटर लाइब्रेरी
- `anydb/icode/icode-gen`：स्वतन्त्र रूपमा चलाउन मिल्ने कोड जनरेसन उपकरण `icode-gen`，जसले सोर्स कोड स्क्यान गरेर `*.icode.mbt` उत्पादन गर्छ

## प्रदर्शन मूल्याङ्कन

`log`、`mesh`、`minecraft_savedata`、`mk48` गरी चारवटै बेन्चमार्क समूहको आधारमा Native（Apple M2 Max）र Wasm-GC（moonrun release）मा आधिकारिक `moonbitlang/protobuf` र `@json` को तुलना：

- `moonbitlang/protobuf` को तुलनामा: दुवै लक्ष्यमा सिरियलाइजेसनको ज्यामितीय औसत थ्रुपुट 16.5x ले बढेको छ (Native 31.0x, Wasm-GC 8.8x), डिसिरियलाइजेसन थ्रुपुट 10.8x ले बढेको छ (Native 8.9x, Wasm-GC 13.0x), र कच्चा आकार 57.5% ले घटेको छ
- `core/json` को तुलनामा: दुवै लक्ष्यमा सिरियलाइजेसनको ज्यामितीय औसत थ्रुपुट 23.6x ले बढेको छ (Native 33.1x, Wasm-GC 16.8x), डिसिरियलाइजेसन थ्रुपुट 28.8x ले बढेको छ (Native 26.7x, Wasm-GC 31.1x), र कच्चा आकार 87.6% ले घटेको छ

![MoonBit सिरियलाइजेसन र डिसिरियलाइजेसन थ्रुपुटको तुलना (Native र Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit एन्कोडिङ आकार तुलना（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
