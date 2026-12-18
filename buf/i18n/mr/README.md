# buf

झिरो-कॉपी स्केलेबल बाइट बफर, स्लाइडिंग स्ट्रीमिंग रीड बफर आणि लिटिल-/बिग-एंडियन पूर्णांक रीड-राइट लायब्ररी; Native, Wasm-GC, Wasm आणि JS टार्गट्सना समर्थन.

`FixedArray[Byte]` ला अंतर्गत सातत्यपूर्ण स्टोरेज म्हणून वापरते; राइट-साइड `ByteBuf` इनलाइन पूर्णांक राइट आणि इन-प्लेस पॅचिंग प्रदान करते; रीड-साइड `ReadBuf` अॅमॉर्टाइज्ड लिनियर-टाइम स्लाइडिंग विंडो तसेच झिरो-कॉपी पूर्णांक, ASCII, UTF-8 आणि लाइन-डेलिमिटर शोध प्रदान करते, व निष्क्रिय अवस्थेत आकार कमी करून मेमरी परत देते.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` वापरून बाइनरी संदेश तयार करा आणि लांबी भरून काढा; `ReadBuf` वापरून डेटा पॅकेटचे स्ट्रीमिंग विश्लेषण करा:

```moonbit
// क्षमतेच्या हिंटनुसार राइट बफर तयार करा; क्रमाने आयडेंटिफायर, प्लेसहोल्डर लांबी आणि पेलोड लिहा
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// स्लाइडिंग रीड बफर वापरून फील्ड आणि लाइन-डेलिमिटर क्रमवार वाचा
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## इंटरफेसचे स्पष्टीकरण

### राइट बफर

- `ByteBuf(capacity?)`: पर्यायी प्रारंभिक क्षमतेनुसार राइट बफर तयार करते
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: लिहिलेल्या बाइट्सची संख्या, अंतर्गत क्षमता आणि `FixedArray[Byte]` विचारता
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: बफर पुनर्वापर, लांबी समायोजन किंवा निष्क्रियतेत आकार कमी करणे
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: एकल-बाइट, निश्चित-लांबीचा अॅरे खंड, `BytesView`, UTF-8 मजकूर व झिरो-अलोकेशन दशांश पूर्णांक जोडणे
- `utf8_byte_length(text)`: `write_string_utf8` मधील बाइट्सशी जुळणारी UTF-8 लांबी झिरो-अलोकेशनने मोजणे
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: लिटिल-एंडियन पूर्णांक जोडणे आणि इन-प्लेस पॅचिंग
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: बिग-एंडियन पूर्णांक जोडणे आणि इन-प्लेस पॅचिंग
- `view()` / `to_bytes()`: लिहिलेल्या भागाचा झिरो-कॉपी `BytesView` परत करते किंवा अपरिवर्तनीय `Bytes` एक्सपोर्ट करते

### स्लाइडिंग रीड बफर

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: स्थायी क्षमता आणि निष्क्रिय-रिकव्हरी कमाल मर्यादा असलेला स्ट्रीमिंग रीड बफर तयार करते
- `push(chunk)` / `consume(n)` / `clear()`: चंक जोडणे, कंझ्युम विंडो पुढे सरकवणे, व मर्यादा ओलांडल्यानंतर कंझ्युम शून्य झाल्यावर स्थायी क्षमतेपर्यंत आकार कमी करणे
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: अवाचलेल्या विंडोची माहिती, इंडेक्स-बेस्ड रीड, झिरो-कॉपी व्ह्यू स्लाइस व बाइट एक्सट्रॅक्शन
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: बिग- आणि लिटिल-एंडियन पूर्णांकांचे झिरो-कॉपी रीड
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR-आधारित झिरो-अलोकेशन साइन्ड दशांश ASCII पूर्णांक पार्सिंग आणि ओव्हरफ्लो तपासणी
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: झिरो-कॉपी ASCII तपासणी, केस-अग्नोअर तुलना आणि स्ट्रिंग डिकोडिंग
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: एकल-बाइट, CRLF व रिक्त-रांग डेलिमिटरची स्थाने शोधणे

### फिक्स्ड बफर आणि टेक्स्ट-बाइट कन्व्हर्जन टूल्स

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` मधील निर्दिष्ट ऑफसेटवरील पूर्णांक वाचणे
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` साठी थेट लिटिल-एंडियन रीड-राइट
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 बाइट्स आणि सिंगल-बाइट JS स्ट्रिंगमधील द्विदिश रूपांतरण

## कार्यक्षमता मूल्यांकन

${ ./bench.md }

बेंचमार्किंग सोर्स कोड आणि चार्टिंग स्क्रिप्टसाठी [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) पहा.
