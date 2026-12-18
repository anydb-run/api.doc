# buf/bench

उच्च-प्रदर्शन बाइट बफ़र और ज़ीरो-कॉपी स्कैनिंग बेंचमार्क सूट, जो [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` और `ReadBuf`) की तुलना मानक लाइब्रेरी के `@buffer.Buffer`, `BytesView` और स्केलर पार्सिंग कार्यान्वयन से करती है।

## चलाने का तरीका

Native या Wasm-GC में release बेंचमार्क चलाएँ:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

बेंचमार्क स्क्रिप्ट के माध्यम से चलाएँ और तुलनात्मक चार्ट या प्रोफ़ाइलिंग हॉटस्पॉट आउटपुट करें:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## मूल्यांकन आइटम

- `push_u32_le_4k` / `push_u64_le_4k`: लिटिल-एंडियन क्रम में 32-बिट और 64-बिट अनसाइंड पूर्णांकों का बैच राइट
- `push_bytes_64k` / `push_utf8_4k`: बड़े बाइट स्लाइस का एपेंड और ASCII/UTF-8 स्ट्रिंग एन्कोडिंग राइट
- `frame_mux_4k`: लेंथ बैकफिल (`patch_uint32_le`) के साथ मल्टी-फ्रेम बाइनरी पैकेट मल्टीप्लेक्सिंग राइट
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` में सिंगल बाइट (`\n`) और लाइन-ब्रेक (`\r\n`) की हाई-स्पीड स्कैनिंग
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` से ASCII दशमलव पूर्णांकों का बैच पार्स
