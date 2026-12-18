Na základe Apple M2 Max (ARM64 / ARMv8 NEON) a AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), porovnanie priepustnosti `@color` a C `libwebp` pri premenách RGB8 / RGBA8 a YUV420 aj bilineárnom nadvzorkovaní chrominancie v rozlíšeniach SD a HD:

![Porovnanie priepustnosti MoonBit color a C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Priama transformácia (`rgb_to_yuv_512` a `rgba_to_yuv_1080p`): využíva vektorové načítavanie viacerých pixelov v skupinách a celočíselné pevnoučiarkové maticové násobenie so sčítaním; natívny backend spája podvzorkovanie chrominancie pri NEON aj AVX2
- Spätné bilineárne nadvzorkovanie (`yuv_to_rgb_512` a `yuv_to_rgba_1080p`): porovnanie s referenčnou cestou `WebPPictureYUVAToARGB` v `libwebp`, pri zachovaní konzistentnosti výstupných bitov podľa BT.601
- Cieľ Wasm-GC nahrádza násobenie a orezávanie pixel po pixelu vyhľadávaním v LUT bez vetvenia a rozbalením scanline, čím zabezpečuje deterministickosť naprieč platformami aj rýchlosť vykonávania
