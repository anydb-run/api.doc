Na podlagi Apple M2 Max (ARM64 / ARMv8 NEON) in AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) primerjava pretoka podatkov med `@color` in C `libwebp` pri medsebojni pretvorbi RGB8 / RGBA8 in YUV420 ter dvojni linearni interpolaciji barvnih komponent v standardni in visoki ločljivosti:

![Primerjava pretoka podatkov med MoonBit color in C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Pretvorba v naprej (`rgb_to_yuv_512` in `rgba_to_yuv_1080p`): uporaba vektorskega nalaganja več slikovnih pik naenkrat ter matričnega množenja in seštevanja z celoštevilskimi fiksno vejnimi števili; Native backend združuje zmanjševanje vzorčenja barvnih komponent pri NEON in AVX2
- Obratna dvojna linearna interpolacija (`yuv_to_rgb_512` in `yuv_to_rgba_1080p`): primerjava z referenčno potjo `WebPPictureYUVAToARGB` v `libwebp`, ob ohranjanju konsistentnosti izhodnih bitov glede na BT.601
- Cilj Wasm-GC z uporabo LUT-preglednic brez vej in razširitvijo po skenirnih vrsticah nadomešča postopno množenje in obrezovanje na ravni posameznih slikovnih pik, s čimer hkrati zagotavlja determinističnost med platformami in visoko izvedbeno hitrost
