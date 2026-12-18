Baserat på Apple M2 Max (ARM64 / ARMv8 NEON) och AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) jämförs genomströmningen hos `@color` och C `libwebp` vid konvertering i båda riktningarna mellan RGB8 / RGBA8 och YUV420 samt vid bilinjär kromauppsampling i standardupplösning och högupplösning:

![Jämförelse av genomströmningen hos MoonBit color och C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Framåtkonvertering (`rgb_to_yuv_512` och `rgba_to_yuv_1080p`): vektorinläsning av grupperade pixlar samt matrismultiplikation och -ackumulering med heltal i fixpunktsformat används, och Native-backenden slår samman kromanedsamplingen i NEON- och AVX2-versionerna
- Omvänd bilinjär uppsampling (`yuv_to_rgb_512` och `yuv_to_rgba_1080p`): jämförelse med referensvägen `WebPPictureYUVAToARGB` i `libwebp`, samtidigt som BT.601-utdatan förblir bitidentisk
- Wasm-GC-målet ersätter multiplikation och begränsning pixel för pixel med grenfria LUT-uppslag och avrullning av skanningsrader, vilket balanserar plattformsoberoende determinism mot exekveringshastighet
