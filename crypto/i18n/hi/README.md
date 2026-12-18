# crypto

एक पूर्णतः MoonBit में विकसित क्रिप्टोग्राफिक प्राथमिकताओं और रैंडम बाइट एक्सटेंशन लाइब्रेरी, जो Native और Wasm-GC दोनों टार्गेट को समर्थन करती है, और रनटाइम की अंतर्निहित क्रिप्टोग्राफी बाइंडिंग पर निर्भर नहीं करती।

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 और कॉन्स्टेंट-टाइम तुलना को कवर करती है, जो PostgreSQL SCRAM-SHA-256 / MD5 प्रमाणीकरण और डाइजेस्ट एन्कोडिंग की आवश्यकताओं को पूर्ण करती है; Native प्लेटफॉर्म पर रैंडम बाइट्स सिस्टम एंट्रॉपी स्रोत को प्लेटफॉर्म क्रिप्टोग्राफी इंटरफ़ेस के माध्यम से पढ़े जाते हैं, जबकि Cloudflare Workers जैसे Wasm-GC होस्ट एनवायरनमेंट में हुक के माध्यम से होस्ट रैंडम स्रोत इंजेक्ट किया जा सकता है।

## उपयोग उदाहरण

`moon.pkg` में इसे इम्पोर्ट करें:

```moonbit
import {
  "anydb/api/crypto",
}
```

मैसेज डाइजेस्ट की गणना करें, की डेरीवेशन करें और कॉन्स्टेंट-टाइम सत्यापन करें:

```moonbit
// SHA-256 और HMAC-SHA256 डाइजेस्ट की गणना करें
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 नियमों के अनुसार PBKDF2 की डेरीवेशन करें
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// टाइमिंग साइड-चैनल से बचने के लिए कॉन्स्टेंट-टाइम तुलना का उपयोग करें
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

बिना OS रैंडम डिवाइस वाले एनवायरनमेंट (जैसे Cloudflare Workers) में, स्टार्टअप पर होस्ट रैंडम स्रोत पंजीकृत करें:

```moonbit
// होस्ट द्वारा प्रदान किए गए क्रिप्टोग्राफिक-ग्रेड रैंडम बाइट जनरेटर को इंजेक्ट करें
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## इंटरफ़ेस विवरण

### डाइजेस्ट और प्रमाणीकरण एल्गोरिदम

- `sha256(data)` / `sha256_hex(data)`: SHA-256 के रॉ बाइट्स या हेक्साडेसिमल स्ट्रिंग की गणना करें
- `sha1(data)` / `sha1_hex(data)`: SHA-1 के रॉ बाइट्स या हेक्साडेसिमल स्ट्रिंग की गणना करें (जैसे स्क्रिप्ट डाइजेस्ट सत्यापन और हैंडशेक गणना)
- `hmac_sha256(key, msg)`: HMAC-SHA256 मैसेज ऑथेंटिकेशन कोड की गणना करें
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 डेरीव्ड की की गणना करें
- `md5(data)` / `md5_hex(data)`: MD5 डाइजेस्ट की गणना करें, जिसका उपयोग PostgreSQL के पारंपरिक MD5 प्रमाणीकरण के लिए किया जाता है
- `constant_time_eq(a, b)`: निश्चित-लंबाई बाइट स्लाइस की कॉन्स्टेंट-टाइम तुलना करें

### एन्कोडिंग और सुरक्षित रैंडमनेस

- `hex_encode(data)` / `hex_decode(str)`: लोअरकेस हेक्साडेसिमल एन्कोडिंग और सख्त सम लंबाई ASCII हेक्साडेसिमल डिकोडिंग; अमान्य फ़ॉर्मेट होने पर `CryptoError` उछाला जाता है
- `base64_encode(data)` / `base64_decode(str)`: स्टैंडर्ड Base64 एन्कोडिंग और डिकोडिंग; फ़ॉर्मेट त्रुटि होने पर `CryptoError` उछाला जाता है
- `base64url_encode(data)` / `base64url_decode(str)`: पैडिंग-रहित URL-सुरक्षित Base64 (RFC 4648) एन्कोडिंग और डिकोडिंग; अंतिम बिट्स का सत्यापन करता है और अमान्य इनपुट पर `CryptoError` उछाला जाता है
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: सुरक्षित रैंडम बाइट्स प्राप्त करें, कस्टम रैंडम स्रोत हुक पंजीकृत करें और जांचें कि वर्तमान एनवायरनमेंट में उपलब्ध CSPRNG है या नहीं

सोर्स कोड और यूनिट टेस्ट [crypto](https://github.com/anydb-run/api/tree/main/crypto) में देखें।
