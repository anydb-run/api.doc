Apple M2 Max (ARM64) व AMD Ryzen AI Max+ 395 (x86_64) वर, डिफॉल्ट कॅनव्हस आकारात `@captcha` (Native C/SIMD व Wasm-GC) तसेच Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) यांच्या निर्मिती, रेंडरिंग व पडताळणी थ्रूपुटची तुलना:

![MoonBit captcha व Rust captcha_verify यांच्या थ्रूपुटची तुलना](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- संपूर्ण निर्मिती प्रक्रियेत कण रेंडरिंग व डायनॅमिक WebP एन्कोडिंगसाठी लागणारा वेळ स्वतंत्रपणे मोजला जातो; Native बॅकएंडमध्ये स्ट्रक्चर-अॅरे कण-फेज, NEON / AVX2 स्कायलाइट ड्रॉइंग व ब्रांच-रहित लाइट-स्पॉट अॅलियासिंग सक्षम केलेले आहे
- संकेत-निर्देशांक निष्कर्षण (`targets`) व क्लिक पडताळणी (`verify`) यांमध्ये केवळ BLAKE3 व WyRand अवस्था-गणना समाविष्ट असते; पिक्सेल बफर एन्कोड किंवा डिकोड करण्याची गरज नसते
- समान कॉन्फिगरेशन, सॉल्ट व सीड अंतर्गत Wasm-GC व Native यांच्या निर्मितीत प्रत्येक निर्देशांकावरील हिट-स्थाने अगदी समान असतात
