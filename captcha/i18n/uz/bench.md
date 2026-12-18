Apple M2 Max (ARM64) va AMD Ryzen AI Max+ 395 (x86_64) asosida standart tuval o‘lchamida `@captcha` (Native C/SIMD va Wasm-GC) hamda Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) ning yaratish, renderlash va tekshirish unumdorligini taqqoslash:

![MoonBit captcha va Rust captcha_verify unumdorligi taqqoslashi](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- To‘liq yaratish jarayonida zarrachalar renderlashi va dinamik WebP kodlashga ketgan vaqt alohida hisobga olinadi; Native backend’da strukturalar massividagi zarracha fazalari, NEON/AVX2 osmon yorug‘ligi tasviri va shoxlanmas yorug‘lik dog‘lari antialiasingi faollashtirilgan
- Koordinatalarni aniqlash (`targets`) va bosishni tekshirish (`verify`) faqat BLAKE3 hamda WyRand holatlarini hisoblashni o‘z ichiga oladi, piksel buferini kodlash yoki dekodlash talab etilmaydi
- Wasm-GC va Native bir xil konfiguratsiya, tuz va urug‘ ostida koordinata bo‘yicha bir xil tegish joylarini hosil qiladi
