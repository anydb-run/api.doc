# crc

पूर्णपणे MoonBit मध्ये अंमलबजावणी केलेली लूप रिडंडन्सी चेक लायब्ररी, जी Native, Wasm-GC, Wasm आणि JS लक्ष्यांना समर्थन देते.

यात अंतर्निहित CRC16-XMODEM, CRC16-CCITT-FALSE तसेच पॅरेलल लुकअप-टेबल ऑप्टिमायझेशन वापरणारे CRC32 आणि CRC32C समाविष्ट आहेत; तसेच इन्क्रेमेंटल स्ट्रीमिंग कॅल्क्युलेटर आणि GF(2) मॅट्रिक्स मर्ज इंटरफेसही उपलब्ध आहेत.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/crc",
}
```

एकदाच गणना करा किंवा खंडांमध्ये इन्क्रेमेंटल गणना करून चेकसम एकत्रित करा:

```moonbit
// CRC16-XMODEM, CRC32 आणि CRC32C यांची एकदाच गणना करा
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// खंडांमध्ये इन्क्रेमेंटल गणना केल्यानंतर रीसेट करून पुन्हा वापरा
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// मूळ डेटा नसतानाही दोन डेटा खंडांचे चेकसम एकत्रित करता येते
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## अल्गोरिदम आणि वैशिष्ट्ये

- सर्व इंटरफेस `BytesView` स्वीकारतात; खंडित वाचनासाठी कॉपी करण्याची आवश्यकता नाही
- CRC32 आणि CRC32C स्लाइस-बेस्ड लुकअप-टेबलचा मुख्य लूप वापरतात; प्रत्येक इटरेशनमध्ये एकाच वेळी अनेक बाइट्स प्रक्रिया करून मोठ्या डेटा खंडांची थ्रूपुट वाढवतात
- `crc32_combine` आणि `crc32c_combine` हे GF(2) मॅट्रिक्सच्या द्रुत घातांकावर आधारित आहेत आणि लॉगरिदमिक वेळेत खंडित चेकसम एकत्रित करतात

## इंटरफेसचे स्पष्टीकरण

### सोळा-बिट चेकसम

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: बाइट स्लाइस किंवा केवळ ASCII स्ट्रिंगचे CRC16-XMODEM एकदाच गणना करते (प्रारंभिक मूल्य पूर्णपणे शून्य असते; क्लस्टर स्लॉट हॅशिंगसाठी योग्य)
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE एकदाच गणना करते
- `Crc16::xmodem()` / `Crc16::ccitt()`: इन्क्रेमेंटल कॅल्क्युलेटर तयार करते; `update(chunk)`, `finalize()` आणि `reset()` सोबत वापरा

### बत्तीस-बिट चेकसम

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 आणि Castagnoli चेकसम एकदाच गणना करतात
- `Crc32::ieee()` / `Crc32::castagnoli()`: इन्क्रेमेंटल कॅल्क्युलेटर तयार करते; `update(chunk)`, `finalize()` आणि `reset()` सोबत वापरा
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: शेजारील दोन चेकसम एकत्रित करून संयुक्त डेटाचे चेकसम तयार करतात

सोर्स कोड आणि चाचण्यांसाठी [crc](https://github.com/anydb-run/api/tree/main/crc) पाहा.
