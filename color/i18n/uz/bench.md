Apple M2 Max (ARM64 / ARMv8 NEON) va AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) asosida `@color` va C `libwebp` ning standart hamda yuqori aniqlikdagi rezolyutsiyalarda RGB8 / RGBA8 bilan YUV420 o‘zaro o‘zgartirish va chiziqli ikkilik rang ko‘tarish orqali o‘tish tezligi:

![MoonBit color va C libwebp o‘tish tezligi taqqoslashi](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- To‘g‘ri yo‘nalishdagi o‘zgartirishlar (`rgb_to_yuv_512` va `rgba_to_yuv_1080p`): bir nechta pikselni guruhlab vektor tarzda yuklash hamda butun sonli qo‘zg‘almas nuqtali matritsaviy ko‘paytirish-yig‘ishdan foydalaniladi; Native backend NEON va AVX2 da rang komponentlarini pastga namunalashni birlashtiradi
- Teskari chiziqli ikkilik ko‘tarish (`yuv_to_rgb_512` va `yuv_to_rgba_1080p`): `libwebp` dagi `WebPPictureYUVAToARGB` referens yo‘li bilan taqqoslanadi, BT.601 chiqish bitlari izchilligi saqlanadi
- Wasm-GC maqsadi nol shoxli LUT jadvali hamda qatorni yoyish orqali har bir piksel bo‘yicha ko‘paytirish va kesishni almashtiradi, bu esa platformalararo aniqlik va bajarilish tezligini birgalikda ta’minlaydi
