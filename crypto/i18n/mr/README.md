# crypto

पूर्णतः MoonBit मध्ये वापरून विकसित केलेली क्रिप्टोग्राफिक प्रिमिटिव्ह्स आणि रँडम बाइट्स एक्स्टेंशन लायब्रेरी; Native आणि Wasm-GC टार्गेट्स दोन्हींचे समर्थन देते, रनटाइममधील इन-बिल्ट क्रिप्टोग्राफिक बाइंडिंग्सवर अवलंबून नाही.

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 आणि कन्स्टंट-टाइम तुलनांचे धोरण, PostgreSQL SCRAM-SHA-256 / MD5 प्रमाणीकरण आणि सारांश कोडिंगची आवश्यकता पूर्ण करते; रँडम बाइट्स Native बाजूस प्लॅटफॉर्म क्रिप्टोग्राफिक इंटरफेसद्वारे सिस्टम एंट्रॉपी सोर्स वाचतात, Cloudflare Workers सारख्या Wasm-GC होस्ट वातावरणात हुकद्वारे होस्ट रँडम सोर्स इन्जेक्ट करता येतो.

## वापराचे उदाहरण

`moon.pkg` मध्ये समाविष्ट करा:

```moonbit
import {
  "anydb/api/crypto",
}
```

मेसेज डायजेस्ट, की डेरिवेशन आणि कन्स्टंट-टाइम व्हेरिफिकेशन काढा:

```moonbit
// SHA-256 आणि HMAC-SHA256 डायजेस्ट काढा
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 नियमांनुसार PBKDF2 की डेरिवेशन चालवा
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// टाइमिंग साइड-चॅनल टाळण्यासाठी कन्स्टंट-टाइम तुलना वापरा
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

OS रँडम डिवाइस नसलेल्या वातावरणात (उदा. Cloudflare Workers), स्टार्टअपवेळी होस्ट रँडम सोर्स नोंदवा:

```moonbit
// होस्टकडे प्रदान केलेला क्रिप्टो-ग्रेड रँडम बाइट्स जनरेटर इन्जेक्ट करा
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## इंटरफेस स्पष्टीकरण

### डायजेस्ट आणि ऑथ्हेंटिकेशन अल्गोरिदम

- `sha256(data)` / `sha256_hex(data)`: SHA-256 चे मूळ बाइट्स किंवा हॅक्सडेसिमल स्ट्रिंग काढते
- `sha1(data)` / `sha1_hex(data)`: SHA-1 चे मूळ बाइट्स किंवा हॅक्सडेसिमल स्ट्रिंग काढते (उदा. स्क्रिप्ट डायजेस्ट व्हेरिफिकेशन आणि हँडशेक गणना)
- `hmac_sha256(key, msg)`: HMAC-SHA256 मेसेज ऑथ्हेंटिकेशन कोड (MAC) काढते
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 डेरिव्ह्ड की काढते
- `md5(data)` / `md5_hex(data)`: MD5 डायजेस्ट काढते; PostgreSQL च्या पारंपरिक MD5 ऑथ्हेंटिकेशनसाठी वापरले जाते
- `constant_time_eq(a, b)`: सम-लांबीच्या बाइट स्लाइसची कन्स्टंट-टाइम तुलना

### कोडिंग आणि सुरक्षित रँडमनेस

- `hex_encode(data)` / `hex_decode(str)`: लोअरकेस हॅक्सडेसिमल एन्कोडिंग आणि कठोर सम-लांबी ASCII हॅक्सडेसिमल डीकोडिंग, अवैध फॉरमॅट असल्यास `CryptoError` उडवते
- `base64_encode(data)` / `base64_decode(str)`: स्टँडर्ड Base64 एन्कोडिंग आणि डीकोडिंग, फॉरमॅट त्रुटी असल्यास `CryptoError` उडवते
- `base64url_encode(data)` / `base64url_decode(str)`: पॅडिंगशिवाय URL-सुरक्षित Base64 (RFC 4648) एन्कोडिंग आणि डीकोडिंग, टेल बिट्स तपासते आणि अवैध इनपुट असल्यास `CryptoError` उडवते
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: सुरक्षित रँडम बाइट्स मिळवा, कस्टम रँडम सोर्स हुक नोंदवा, आणि सध्याच्या वातावरणात उपलब्ध CSPRNG आहे की नाही ते तपासा

सोर्स कोड आणि युनिट टेस्ट्ससाठी [crypto](https://github.com/anydb-run/api/tree/main/crypto) पहा.
