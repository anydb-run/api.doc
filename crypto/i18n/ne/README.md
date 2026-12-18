# crypto

पूर्ण रूपमा MoonBit मा कार्यान्वयन गरिएको एन्क्रिप्सन प्रिमिटिभ र यादृच्छिक बाइट विस्तार लाइब्रेरी, जसले Native र Wasm-GC दुवै लक्ष्यलाई समर्थन गर्छ र रनटाइमका अंतर्निहित क्रिप्टोग्राफी बाइन्डिङमा निर्भर हुनुपर्दैन।

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 र स्थिर-समय तुलनालाई समेट्छ, जसले PostgreSQL को SCRAM-SHA-256 / MD5 प्रमाणीकरण तथा सारांश एन्कोडिङका आवश्यकताहरू पूरा गर्छ; Native पक्षमा यादृच्छिक बाइटहरू प्लेटफर्मको क्रिप्टोग्राफी इंटरफेसमार्फत सिस्टमको एन्ट्रोपी स्रोतबाट पढिन्छन्, जबकि Cloudflare Workers जस्ता Wasm-GC होस्ट वातावरणमा हुक मार्फत होस्टको यादृच्छिक स्रोत समावेश गर्न सकिन्छ।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/crypto",
}
```

सन्देशको सारांश गणना गर्नुहोस्, कुञ्जी व्युत्पन्न गर्नुहोस् र स्थिर-समय जाँच गर्नुहोस्:

```moonbit
// SHA-256 र HMAC-SHA256 सारांश गणना गर्नुहोस्
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 नियमअनुसार PBKDF2 कुञ्जी व्युत्पत्ति गर्नुहोस्
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// समय-आधारित साइड-च्यानल रोक्न स्थिर-समय तुलना प्रयोग गर्नुहोस्
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

अपरेटिङ सिस्टमको यादृच्छिक डिभाइस नभएको वातावरणमा (जस्तै Cloudflare Workers), सुरु हुँदा होस्टको यादृच्छिक स्रोत दर्ज गर्नुहोस्:

```moonbit
// होस्टद्वारा उपलब्ध गराइएको क्रिप्टोग्राफी-स्तरीय यादृच्छिक बाइट जनरेटर समावेश गर्नुहोस्
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## इंटरफेस विवरण

### सारांश र प्रमाणीकरण एल्गोरिदम

- `sha256(data)` / `sha256_hex(data)`: SHA-256 का मूल बाइट वा हेक्साडेसिमल स्ट्रिङ गणना गर्छ
- `sha1(data)` / `sha1_hex(data)`: SHA-1 का मूल बाइट वा हेक्साडेसिमल स्ट्रिङ गणना गर्छ (जस्तै स्क्रिप्ट सारांश जाँच र ह्यान्डसेक गणना)
- `hmac_sha256(key, msg)`: HMAC-SHA256 सन्देश प्रमाणीकरण कोड गणना गर्छ
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 व्युत्पन्न कुञ्जी गणना गर्छ
- `md5(data)` / `md5_hex(data)`: MD5 सारांश गणना गर्छ, जुन PostgreSQL को पारम्परिक MD5 प्रमाणीकरणका लागि प्रयोग हुन्छ
- `constant_time_eq(a, b)`: समान लम्बाइका बाइट स्लाइसहरूको स्थिर-समय तुलना गर्छ

### एन्कोडिङ र सुरक्षित यादृच्छिकता

- `hex_encode(data)` / `hex_decode(str)`: साना अक्षरको हेक्साडेसिमल एन्कोडिङ र कडाइका साथ समान लम्बाइको ASCII हेक्साडेसिमल डिकोडिङ गर्छ; अवैध प्रारूपमा `CryptoError` उत्पन्न गर्छ
- `base64_encode(data)` / `base64_decode(str)`: मानक Base64 एन्कोडिङ र डिकोडिङ गर्छ; प्रारूपमा त्रुटि भएमा `CryptoError` उत्पन्न गर्छ
- `base64url_encode(data)` / `base64url_decode(str)`: प्याडिङरहित URL-सुरक्षित Base64 (RFC 4648) एन्कोडिङ र डिकोडिङ गर्छ; अन्तिम बिटहरूको जाँच गर्छ र अवैध इनपुटमा `CryptoError` उत्पन्न गर्छ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: सुरक्षित यादृच्छिक बाइटहरू प्राप्त गर्नु, अनुकूलित यादृच्छिक स्रोत हुक दर्ज गर्नु र वर्तमान वातावरणमा उपलब्ध CSPRNG छ कि छैन पत्ता लगाउनु

सोर्स कोड र युनिट परीक्षणहरू [crypto](https://github.com/anydb-run/api/tree/main/crypto) मा हेर्नुहोस्।
