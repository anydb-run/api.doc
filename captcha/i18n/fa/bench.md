بر پایهٔ Apple M2 Max (ARM64) و AMD Ryzen AI Max+ 395 (x86_64)، با ابعاد پیش‌فرض بوم، مقایسهٔ نرخ تولید، رندر و تأیید `@captcha` (نسخهٔ بومی C/SIMD و Wasm-GC) و Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify):

![مقایسهٔ نرخ پردازش MoonBit captcha و Rust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- در فرایند کامل تولید، زمان رندر ذرات و کدگذاری پویای WebP جداگانه اندازه‌گیری می‌شود؛ بک‌اند بومی از فاز ذراتِ آرایهٔ ساختارها، رندر نور آسمان با NEON / AVX2 و آمیختگی بدون شاخهٔ لکه‌های نوری بهره می‌برد
- استنتاج مختصات پیشنهادی (`targets`) و تأیید کلیک (`verify`) صرفاً شامل محاسبهٔ حالت BLAKE3 و WyRand است و نیازی به کدگذاری یا رمزگشایی بافر پیکسل ندارد
- Wasm-GC و نسخهٔ بومی با پیکربندی، نمک و بذر یکسان، موقعیت‌های برخوردیِ کاملاً یکسان در هر مختصه تولید می‌کنند
