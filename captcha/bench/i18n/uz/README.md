# captcha/bench

Yorug'lik zarrachali bosib tanlash CAPTCHA yaratish, zarrachalarni renderlash, WebP animatsiya kodlash hamda bosishni tekshirishni qamrab olgan boshidan oxirigacha unumdorlik mezonlari to'plami.

Asosiy kutubxona [captcha](https://github.com/anydb-run/api/tree/main/captcha) manzilida joylashgan; taqqoslash ko'rsatkichlari asosiy kutubxona hujjatlaridagi unumdorlikni baholash bo'limida keltirilgan.

## Ishga tushirish usuli

Native va Wasm-GC boshidan oxirigacha mezon testlarini ishga tushirish:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

MoonBit va Rust boshidan oxirigacha taqqoslash mezonlarini ishga tushirib natijalarni shakllantirish:

```bash
bun ./captcha/bench/script/run.js
```

Samplash va disasmblash vositalaridan foydalanib faol funksiyalarni tahlil qilish:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Baholash yo'nalishlari

- Sinov to'liq generatsiyasi: joylashuvni rejalash, tabiiy yorug'lik interpolatsiyasi, zarrachalarni renderlash va WebP animatsiya kodlashga ketgan umumiy vaqt
- Faqat zarrachalarni renderlash: `targets` joylashuvi hamda har bir kadrda zarrachalar va fon sinteziga ketgan vaqtni ajratib hisobga olish
- Faqat nishon koordinatalarini chiqarish: sof BLAKE3 va WyRand orqali koordinatalarni hosil qilishga ketgan vaqtni baholash
- Bosishni tekshirish: saqlash xarajatlari va doiraviy soha mosligini tasdiqlashga ketgan vaqtni baholash
