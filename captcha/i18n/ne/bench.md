Apple M2 Max（ARM64）र AMD Ryzen AI Max+ 395（x86_64）मा आधारित, डिफल्ट क्यानभास आकारमा `@captcha`（Native C/SIMD र Wasm-GC）तथा Rust को [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) को जनन, रेन्डरिङ र सत्यापन थ्रुपुटको तुलना:

![MoonBit captcha र Rust captcha_verify को थ्रुपुट तुलना](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- पूर्ण जनन प्रक्रियामा कण रेन्डरिङ र डायनामिक WebP एन्कोडिङको समय छुट्टाछुट्टै गणना गरिएको छ; Native ब्याकएन्डमा स्ट्रक्चर ऐरे कण फेज, NEON / AVX2 हेभनलाइट ड्राइङ र बिना-ब्रान्च लाइट-स्पट एलियासिङ सक्रिय छ
- संकेत निर्देशाङ्क व्युत्पत्ति（`targets`）र क्लिक सत्यापन（`verify`）मा BLAKE3 र WyRand अवस्था गणना मात्र समावेश छ; पिक्सेल बफर एन्कोड वा डिकोड गर्नुपर्दैन
- Wasm-GC र Native ले समान कन्फिगरेसन, साल्ट र सिडअन्तर्गत निर्देशाङ्कदरि समान हिट स्थान उत्पादन गर्छन्
