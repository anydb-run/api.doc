Apple M2 Max (ARM64 / ARMv8 NEON) és AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) alapú összehasonlítás a `@color` és a C `libwebp` adatátviteli teljesítményéről SD- és HD-felbontás mellett RGB8 / RGBA8 és YUV420 közötti konverzió és bilineáris króma-felbontás esetén:

![MoonBit color és C libwebp adatátviteli összehasonlítás](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Előirányú konverzió (`rgb_to_yuv_512` és `rgba_to_yuv_1080p`): több pixeles csoportos vektorbetöltés és egész számú rögzítettpontos mátrix-multiplikáció-összeadás; a natív backend a NEON és AVX2 mellett egyesíti a króma-lebontást
- Visszafele irányú bilineáris felbontás (`yuv_to_rgb_512` és `yuv_to_rgba_1080p`): összehasonlítás a `libwebp` `WebPPictureYUVAToARGB` referenciakódoorúttal, BT.601 szerinti bitpontosság fenntartásával
- A Wasm-GC célplatformon ág-mentes LUT-keresés és scanline-fejlesztés helyettesíti a pixelenkénti szorzást és vágást, egyidejűleg biztosítva a platformok közötti determinisztikusságot és a végrehajtási sebességet
