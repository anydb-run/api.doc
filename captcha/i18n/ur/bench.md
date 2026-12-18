Apple M2 Max (ARM64) اور AMD Ryzen AI Max+ 395 (x86_64) پر مبنی طور پر، ڈیفالٹ کینوس سائز پر `@captcha` (Native C/SIMD اور Wasm-GC) اور Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) کی تیاری، رینڈرنگ اور تصدیق کی تھروپٹ کا موازنہ:

![MoonBit captcha اور Rust captcha_verify کی تھروپٹ کا موازنہ](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- مکمل تیاری کے عمل میں ذرّاتی رینڈرنگ اور متحرک WebP کوڈنگ کے اوقات الگ الگ شمار کیے جاتے ہیں؛ Native بیک اینڈ میں اسٹرکچر ایری ذرّاتی فیز، NEON / AVX2 امبینٹ لائٹ رینڈرنگ اور بے شاخِ نورِ نقطہ الیاسنگ فعال ہیں
- اشاروں کے محاذوں کا اخذ (`targets`) اور کلک کی تصدیق (`verify`) صرف BLAKE3 اور WyRand کی حالتِ حساب سے متعلق ہیں، پکسل بفر کی کوڈنگ یا ڈیکوڈنگ کی ضرورت نہیں
- Wasm-GC اور Native ایک ہی کنفیگریشن، سالٹ ویلیو اور سیڈ کے تحت محاذ بہ محاذ یکساں ٹارگیٹ مقامات پیدا کرتے ہیں
