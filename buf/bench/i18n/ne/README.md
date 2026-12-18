# buf/bench

उच्च-कार्यक्षमता बाइट बफर र जीरो-कपी स्क्यानिङ बेन्चमार्क सुइट, जसले [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` र `ReadBuf`）लाई मानक लाइब्रेरी `@buffer.Buffer`、`BytesView` तथा स्केलर पार्सिङ कार्यान्वयनहरूसँग तुलना गर्छ।

## सञ्चालन विधि

Native वा Wasm-GC मा release बेन्चमार्क चलाउनुहोस्:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

बेन्चमार्क स्क्रिप्टमार्फत चलाएर तुलनात्मक चार्ट वा हटस्पट प्रोफाइल आउटपुट गर्नुहोस्:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## मूल्याङ्कन आइटम

- `push_u32_le_4k` / `push_u64_le_4k`: लिटिल-एन्डियन क्रमका 32-बिट र 64-बिट अनसाइन्ड पूर्णाङ्कहरूको थोक लेखन
- `push_bytes_64k` / `push_utf8_4k`: ठूलो बाइट स्लाइस थप्ने कार्य तथा ASCII/UTF-8 स्ट्रिङ एन्कोडिङ लेखन
- `frame_mux_4k`: लम्बाइ पछिबाट भर्ने（`patch_uint32_le`）कार्यसहितका बहु-फ्रेम बाइनरी प्याकेट मल्टिप्लेक्सिङ लेखन
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` मा एकल बाइट（`\n`）र लाइन-ब्रेक（`\r\n`）को उच्च-गति स्क्यानिङ
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` मार्फत ASCII दशमलव पूर्णाङ्कहरूको थोक पार्सिङ
