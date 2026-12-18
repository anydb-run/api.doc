Apple M2 Max (ARM64) और AMD Ryzen AI Max+ 395 (x86_64) के आधार पर, डिफ़ॉल्ट कैनवस आकार पर `@captcha` (Native C/SIMD और Wasm-GC) तथा Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) के जनरेशन, रेंडरिंग और वेरिफ़िकेशन थ्रूपुट की तुलना करें:

![MoonBit captcha और Rust captcha_verify थ्रूपुट तुलना](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- पूरे जनरेशन प्रोसेस में कण रेंडरिंग और डायनामिक WebP एन्कोडिंग के समय का अलग-अलग हिसाब रखें; Native बैकएंड में स्ट्रक्चर-आधारित कण फ़ेज़, NEON / AVX2 स्काईलाइट रेंडरिंग और बिना ब्रांच वाले लाइट-स्पॉट एलियासिंग सक्षम है
- हिंट कोऑर्डिनेट डेरिवेशन (`targets`) और क्लिक वेरिफ़िकेशन (`verify`) में केवल BLAKE3 और WyRand स्टेट गणना शामिल है; पिक्सल बफ़र को एन्कोड या डिकोड करने की ज़रूरत नहीं है
- समान कॉन्फ़िगरेशन, सॉल्ट और सीड के तहत Wasm-GC और Native से प्रत्येक कोऑर्डिनेट पर बिल्कुल एक जैसे हिट पोज़िशन मिलते हैं
