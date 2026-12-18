Apple M2 Maxin (ARM64 / ARMv8 NEON) ja AMD Ryzen AI Max+ 395:n (x86_64 / AVX2 + AVX-512) pohjalta vertailtu `@color`-kirjaston ja C:n `libwebp`-kirjaston läpimäärää standardi- ja korkearesoluutioisissa kuvissa RGB8 / RGBA8- sekä YUV420-muunnosten ja bilineaarisen krominanssin ylänäytteenoton osalta:

![MoonBit color -kirjaston ja C:n libwebp-kirjaston läpimäärävertailu](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Suunnakkaat muunnokset (`rgb_to_yuv_512` ja `rgba_to_yuv_1080p`): monien pikselien ryhmittäisen vektorilatauksen ja kokonaislukupohjaisen kiintopistematriisikertolaskun ja -yhteenlaskun avulla; Native-takapäässä krominanssin alinäytteenotto yhdistetään NEON- ja AVX2-ohjeistoilla
- Käänteinen bilineaarinen ylänäytteenotto (`yuv_to_rgb_512` ja `yuv_to_rgba_1080p`): vertailtu `libwebp`-kirjaston `WebPPictureYUVAToARGB`-referenssipolkuun, jolloin BT.601-tulostuksen bittitason konsistenssi säilytetään
- Wasm-GC-kohteessa pikselikohtainen kertolasku ja rajaaminen korvataan nollahaarautteisilla LUT-hakutaulukoilla ja rivikohtaisella laajennuksella, mikä tasapainottaa alustojenvälistä deterministisyyttä ja suoritusnopeutta
