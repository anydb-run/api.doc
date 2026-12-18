# buf/bench

उच्च-कार्यक्षमता बाइट बफर आणि झिरो-कॉपी स्कॅनिंग बेंचमार्क संच, ज्यात [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` आणि `ReadBuf`) ची तुलना मानक लायब्ररीतील `@buffer.Buffer`, `BytesView` तसेच स्केलर विश्लेषणाच्या अंमलबजावण्यांशी केली जाते.

## चालवण्याची पद्धत

Native किंवा Wasm-GC अंतर्गत रिलीज बेंचमार्क चालवा:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

बेंचमार्क स्क्रिप्टद्वारे चालवून तुलनात्मक आलेख किंवा हॉटस्पॉट विश्लेषण आउटपुट करा:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## मूल्यमापन प्रकल्प

- `push_u32_le_4k` / `push_u64_le_4k`: लिटल-एंडियन क्रमातील 32-बिट आणि 64-बिट अनसाइन्ड पूर्णांकांचे बॅच लेखन
- `push_bytes_64k` / `push_utf8_4k`: मोठ्या बाइट स्लाइस जोडणे आणि ASCII/UTF-8 स्ट्रिंग एन्कोडिंगद्वारे लेखन
- `frame_mux_4k`: लांबीचे पुनर्लेखन (`patch_uint32_le`) असलेल्या अनेक-फ्रेम बाइनरी पॅकेटांचे मल्टिप्लेक्स लेखन
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` वर एकल-बाइट (`\n`) आणि न्यूलाइन (`\r\n`) उच्च-वेगाने स्कॅनिंग
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` द्वारे ASCII दशांश पूर्णांकांचे बॅच विश्लेषण
