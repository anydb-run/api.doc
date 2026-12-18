Na základě Apple M2 Max (ARM64 / ARMv8 NEON) a AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) porovnání propustnosti `@color` a C `libwebp` při vzájemném převodu RGB8 / RGBA8 a YUV420 i bilineárním nadvzorkování chrominance v rozlišeních SD a HD:

![Porovnání propustnosti MoonBit color a C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Přímý převod (`rgb_to_yuv_512` a `rgba_to_yuv_1080p`): využívá vektorové načítání více pixelů ve skupinách a celočíselné pevné-řádové maticové násobení s akumulací; nativní backend slučuje podvzorkování chrominance pod NEON i AVX2
- Zpětné bilineární nadvzorkování (`yuv_to_rgb_512` a `yuv_to_rgba_1080p`): srovnání s referenční cestou `WebPPictureYUVAToARGB` v `libwebp` se zachováním bitové konzistence výstupu BT.601
- Cíl Wasm-GC nahrazuje pixelové násobení s ořezáváním vyhledáváním v bezvětvení LUT a rozvinutím skenovacích linií, přičemž bilanci deterministické chování napříč platformami s rychlostí provedení
