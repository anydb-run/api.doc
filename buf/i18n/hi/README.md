# buf

ज़ीरो-कॉपी स्केलेबल बाइट बफ़र, स्लाइडिंग स्ट्रीमिंग रीड बफ़र और बिग/लिटिल-एंडियन पूर्णांक रीड-राइट लाइब्रेरी, जो Native, Wasm-GC, Wasm और JS लक्ष्यों का समर्थन करती है।

`FixedArray[Byte]` को अंतर्निहित सतत स्टोरेज के रूप में उपयोग करता है; राइट-साइड `ByteBuf` इनलाइन पूर्णांक लेखन और मूल स्थान पर वापस भरना प्रदान करता है, जबकि रीड-साइड `ReadBuf` औसत रूप से रैखिक समय वाली स्लाइडिंग विंडो तथा शून्य-कॉपी इंटीजर, ASCII, UTF-8 और पंक्ति-विभाजक खोज प्रदान करता है, और निष्क्रिय होने पर क्षमता घटाकर मेमोरी लौटाता है।

## उपयोग का उदाहरण

`moon.pkg` में शामिल करें:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` से बाइनरी संदेश बनाएँ और लंबाई भरें, तथा `ReadBuf` से डेटा पैकेट स्ट्रीमिंग रूप में पार्स करें:

```moonbit
// क्षमता संकेत के अनुसार राइट बफ़र बनाएँ, क्रम से पहचानकर्ता, प्लेसहोल्डर लंबाई और पेलोड लिखें
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// स्लाइडिंग रीड बफ़र का उपयोग करके फ़ील्ड और पंक्ति-विभाजक को इंक्रीमेंटली पढ़ें
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## इंटरफ़ेस विवरण

### राइट बफ़र

- `ByteBuf(capacity?)`：वैकल्पिक प्रारंभिक क्षमता के अनुसार राइट बफ़र बनाता है
- `length()` / `capacity()` / `is_empty()` / `raw_data()`：लिखे गए बाइट्स की संख्या, अंतर्निहित क्षमता और `FixedArray[Byte]` की जानकारी देता है
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`：बफ़र का पुन:उपयोग करता है, लंबाई समायोजित करता है या निष्क्रिय होने पर क्षमता घटाता है
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`：एकल बाइट, निश्चित-लंबाई ऐरे का टुकड़ा, `BytesView`, UTF-8 टेक्स्ट और शून्य-आवंटन दशमलव पूर्णांक जोड़ता है
- `utf8_byte_length(text)`：`write_string_utf8` के बाइट्स के समान UTF-8 लंबाई की शून्य-आवंटन गणना करता है
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`：लिटिल-एंडियन पूर्णांक जोड़ता है और मूल स्थान पर वापस भरता है
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`：बिग-एंडियन पूर्णांक जोड़ता है और मूल स्थान पर वापस भरता है
- `view()` / `to_bytes()`：लिखे गए क्षेत्र का शून्य-कॉपी `BytesView` लौटाता है या अपरिवर्तनीय `Bytes` निर्यात करता है

### स्लाइडिंग रीड बफ़र

- `ReadBuf(warm_capacity?, max_idle_capacity?)`：स्थायी क्षमता और निष्क्रियता पर पुनर्प्राप्ति की अधिकतम सीमा वाला स्ट्रीमिंग रीड बफ़र बनाता है
- `push(chunk)` / `consume(n)` / `clear()`：चंक जोड़ता है, उपभोग विंडो को आगे बढ़ाता है, और सीमा पार होने पर उपभोग शून्य होते ही क्षमता को स्थायी क्षमता तक घटाता है
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`：अपठित विंडो की जानकारी देता है, इंडेक्स द्वारा पढ़ने, शून्य-कॉपी व्यू स्लाइसिंग और बाइट निकालने का समर्थन करता है
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`：बिना कॉपी बिग-एंडियन और लिटिल-एंडियन पूर्णांक पढ़ता है
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`：SWAR-आधारित शून्य-आवंटन चिह्नित दशमलव ASCII पूर्णांक पार्सिंग और ओवरफ़्लो जाँच करता है
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`：शून्य-कॉपी ASCII जाँच, केस-असंवेदनशील तुलना और स्ट्रिंग डिकोडिंग करता है
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`：एकल बाइट, CRLF और खाली पंक्ति के विभाजक की स्थिति खोजता है

### निश्चित बफ़र और टेक्स्ट-बाइट रूपांतरण उपकरण

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`：`BytesView` के निर्दिष्ट ऑफ़सेट पर पूर्णांक पढ़ता है
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`：`FixedArray[Byte]` के लिए सीधे लिटिल-एंडियन पढ़ना-लिखना
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`：Latin-1 बाइट्स और सिंगल-बाइट JS स्ट्रिंग्स का द्विदिश रूपांतरण

## प्रदर्शन मूल्यांकन

${ ./bench.md }

मूल्यांकन स्रोत कोड और चार्टिंग स्क्रिप्ट देखें [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)।
