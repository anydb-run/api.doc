Apple M2 Max (ARM64 / macOS) और AMD Ryzen AI Max+ 395 (x86_64 / Linux) पर Native व Wasm-GC release लक्ष्यों में `@buf.ByteBuf`, `@buf.ReadBuf` और MoonBit आधिकारिक मानक लाइब्रेरी `@buffer.Buffer` (`moonbitlang/core/buffer`) की रीड-राइट एवं एनकैप्सुलेशन थ्रूपुट की तुलना:

![MoonBit buf और मानक लाइब्रेरी buffer की थ्रूपुट तुलना](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` और `push_u64_le_4k`: लगातार लिटिल-एंडियन इंटीजर की लेखन, एकल एरे विस्तार रणनीति व इनलाइन बाइट पैकिंग के लेखन ओवरहेड का परीक्षण
- `push_bytes_64k` और `frame_mux_4k`: बड़ी स्लाइस के अद्यतन, हेडर संयोजन, प्लेसहोल्डर व मूल-स्थान पर वापसी-भरण `patch_uint32_le` के पुनर्प्रयोग मार्गों को कवर करता है
- `push_utf8_4k`: ASCII फास्ट-पाथ द्वारा एन्कोडेड बाइट्स की सीधी बैच-कॉपी, जिससे प्रति-अक्षर स्कैन व बार-बार विस्तार से बचाव
- `find_byte_4k` और `find_crlf_4k`: `ReadBuf` SWAR वर्ड-आंतरिक बाइट मास्क से समानांतर डिलीमीटर खोज करके प्रति-बाइट शाखा-निर्णय में कमी
