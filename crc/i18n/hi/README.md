# crc

पूर्णतः MoonBit में लिखी गई सर्कुलर रिडंडेंसी चेक (CRC) लाइब्रेरी, जो Native, Wasm-GC, Wasm और JS लक्ष्यों का समर्थन करती है।

इसमें CRC16-XMODEM, CRC16-CCITT-FALSE, तथा समानांतर लुकअप-टेबल अनुकूलन वाले CRC32 और CRC32C अंतर्निहित हैं, साथ ही इंक्रीमेंटल स्ट्रीमिंग कैलकुलेटर और GF(2) मैट्रिक्स मर्ज इंटरफ़ेस भी उपलब्ध हैं।

## उपयोग का उदाहरण

`moon.pkg` में शामिल करें:

```moonbit
import {
  "anydb/api/crc",
}
```

एक ही बार में गणना करें, या ब्लॉक-आधारित इंक्रीमेंटल गणना करके चेकसम मर्ज करें:

```moonbit
// एक ही बार में CRC16-XMODEM, CRC32 और CRC32C की गणना करें
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// ब्लॉक-आधारित इंक्रीमेंटल गणना के बाद रीसेट कर पुन: उपयोग करें
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// मूल डेटा के बिना दो खंडों के चेकसम को मर्ज किया जा सकता है
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## एल्गोरिदम और विशेषताएँ

- सभी इंटरफ़ेस `BytesView` स्वीकार करते हैं, शेयर्ड रीडिंग के लिए कॉपी की आवश्यकता नहीं है
- CRC32 और CRC32C स्लाइस-बेस्ड लुकअप-टेबल मेन लूप का उपयोग करते हैं, प्रत्येक इटरेशन में एक साथ कई बाइट्स प्रोसेस करके बड़े डेटा खंडों के थ्रूपुट को बढ़ाते हैं
- `crc32_combine` और `crc32c_combine` GF(2) मैट्रिक्स के फ़ास्ट एक्सपोनेंशिएशन पर आधारित हैं, जो लॉगरिदमिक समय में खंडित चेकसम को मर्ज करते हैं

## इंटरफ़ेस विवरण

### सोलह-बिट चेकसम

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: बाइट स्लाइस या शुद्ध ASCII स्ट्रिंग के CRC16-XMODEM की एक ही बार में गणना करें (प्रारंभिक मान पूर्ण शून्य है, क्लस्टर स्लॉट हैशिंग के लिए उपयुक्त)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE की एक ही बार में गणना करें
- `Crc16::xmodem()` / `Crc16::ccitt()`: इंक्रीमेंटल कैलकुलेटर बनाएँ, `update(chunk)`, `finalize()`, `reset()` के साथ उपयोग करें

### बत्तीस-बिट चेकसम

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 और Castagnoli चेकसम की एक ही बार में गणना करें
- `Crc32::ieee()` / `Crc32::castagnoli()`: इंक्रीमेंटल कैलकुलेटर बनाएँ, `update(chunk)`, `finalize()`, `reset()` के साथ उपयोग करें
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: दो आसन्न खंडों के चेकसम को मर्ज करके जोड़े गए डेटा का चेकसम प्राप्त करें

सोर्स कोड और टेस्ट के लिए [crc](https://github.com/anydb-run/api/tree/main/crc) देखें।
