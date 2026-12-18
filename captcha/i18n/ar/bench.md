بناءً على Apple M2 Max (ARM64) وAMD Ryzen AI Max+ 395 (x86_64)، نقارن إنتاجية التوليد والتصيير والتحقق لـ`@captcha` (Native C/SIMD وWasm-GC) وRust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) تحت أبعاد اللوحة الافتراضية:

![مقارنة إنتاجية MoonBit captcha وRust captcha_verify](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- تُستَحصَل مدتا تصيير الجسيمات وترميز WebP الديناميكي بشكل منفصل في مسار التوليد الكامل، مع تفعيل الواجهة الخلفية Native لمصفوفات هياكل الجسيمات ومرحلة الجسيمات ورسم الضوء المحيط عبر NEON / AVX2 وتراكب البقع الضوئية الخالي من التفرعات
- تقتصر استنتاج الإحداثيات (`targets`) والتحقق من النقر (`verify`) على حسابات حالة BLAKE3 وWyRand، ولا تتطلب ترميزًا أو فكَّ ترميز لمخزن البكسلات
- يُنتج كل من Wasm-GC وNative مواقع إصابات متطابقة إحداثيًا تحت نفس الإعدادات والقيمة المالحة والبذرة
