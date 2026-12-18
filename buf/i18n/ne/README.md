# buf

जीरो-कपी स्केलेबल बाइट बफर, स्लाइडिङ स्ट्रिमिङ रिड बफर तथा लिटिल-एन्डियन र बिग-एन्डियन पूर्णाङ्क राइट-रिड लाइब्रेरी, जसले Native, Wasm-GC, Wasm र JS टारगेटहरूलाई समेत समर्थन गर्छ।

`FixedArray[Byte]` लाई आधारभूत निरन्तर भण्डारणका रूपमा प्रयोग गरिन्छ; राइट पक्षको `ByteBuf` ले इनलाइन पूर्णाङ्क लेखन र इन-प्लेस रिफिल प्रदान गर्छ, जबकि रिड पक्षको `ReadBuf` ले अमर्टाइज्ड लिनियर टाइममा स्लाइडिङ विन्डो तथा जीरो-कपी पूर्णाङ्क, ASCII, UTF-8 र लाइन-डेलिमिटर खोजी प्रदान गर्छ, र निष्क्रिय अवस्थामा सिकोडेर मेमोरी फिर्ता गर्छ।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf` प्रयोग गरेर बाइनरी सन्देश तयार पार्नुहोस् र लम्बाइ इन-प्लेसमा रिफिल गर्नुहोस्; `ReadBuf` प्रयोग गरेर प्याकेट डेटा स्ट्रिमिङ रूपमा विश्लेषण गर्नुहोस्:

```moonbit
// क्षमता सङ्केतअनुसार राइट बफर सिर्जना गरी क्रमशः पहिचानकर्ता, प्लेसहोल्डर लम्बाइ र लोड लेख्नुहोस्
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// स्लाइडिङ रिड बफर प्रयोग गरी फिल्डहरू र लाइन-डेलिमिटरहरू क्रमशः पढ्नुहोस्
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## इन्टरफेस विवरण

### राइट बफर

- `ByteBuf(capacity?)`: वैकल्पिक प्रारम्भिक क्षमताअनुसार राइट बफर सिर्जना गर्छ
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: लेखिएका बाइट सङ्ख्या, आधारभूत क्षमता र `FixedArray[Byte]` जाँच गर्छ
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: बफर पुनःप्रयोग गर्ने, लम्बाइ समायोजन गर्ने वा निष्क्रिय अवस्थामा सिकोड्ने
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: एकल बाइट, निश्चित-लम्बाइ एरे खण्ड, `BytesView`, UTF-8 टेक्स्ट र जीरो-अलोकेशन दशमलव पूर्णाङ्क थप्ने
- `utf8_byte_length(text)`: `write_string_utf8` का बाइटहरूसँग मिल्ने UTF-8 लम्बाइ जीरो-अलोकेशनमा गणना गर्छ
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: लिटिल-एन्डियन पूर्णाङ्क थप्ने र इन-प्लेस रिफिल गर्ने
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: बिग-एन्डियन पूर्णाङ्क थप्ने र इन-प्लेस रिफिल गर्ने
- `view()` / `to_bytes()`: लेखिएको क्षेत्रको जीरो-कपी `BytesView` फिर्ता गर्छ वा अपरिवर्तनीय `Bytes` निर्यात गर्छ

### स्लाइडिङ रिड बफर

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: स्थायी क्षमता र निष्क्रिय पुनर्प्राप्ति सीमासहितको स्ट्रिमिङ रिड बफर सिर्जना गर्छ
- `push(chunk)` / `consume(n)` / `clear()`: नयाँ खण्ड थप्ने, उपभोग विन्डो अगाडि सार्ने, र सीमा पार भएपछि उपभोग शून्य हुँदा स्थायी क्षमतामा सिकोड्ने
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: नपढिएको विन्डो जाँच्ने, इन्डेक्सबाट पढ्ने, जीरो-कपी भ्यु स्लाइस र बाइट निष्कर्षण
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: जीरो-कपी बिग-एन्डियन र लिटिल-एन्डियन पूर्णाङ्क रिड
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR आधारित जीरो-अलोकेशन चिह्नयुक्त दशमलव ASCII पूर्णाङ्क विश्लेषण र ओभरफ्लो जाँच
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: जीरो-कपी ASCII जाँच, केस-अनदेखा तुलना र स्ट्रिङ डिकोडिङ
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: एकल बाइट, CRLF र खाली-लाइन डेलिमिटर स्थान खोज्ने

### स्थिर बफर र टेक्स्ट-बाइट रूपान्तरण उपकरण

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView` को निर्दिष्ट अफसेटबाट पूर्णाङ्क पढ्ने
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` का लागि लिटिल-एन्डियन प्रत्यक्ष राइट-रिड
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 बाइट र एकल-बाइट JS स्ट्रिङबीच दुईदिशात्मक रूपान्तरण

## प्रदर्शन मूल्याङ्कन

${ ./bench.md }

मूल्याङ्कनको सोर्स कोड र चार्टिङ स्क्रिप्ट [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench) मा हेर्नुहोस्।
