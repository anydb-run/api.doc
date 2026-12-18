Duke u bazuar në Apple M2 Max (ARM64 / ARMv8 NEON) dhe AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), krahasohet prodhimi i `@color` me C `libwebp` për shndërrime të ndërsjella RGB8 / RGBA8 dhe YUV420, si dhe përgjithësim bilinear i ngjyrës, në rezolucione standarde dhe të larta:

![Krahasimi i prodhimit mes MoonBit color dhe C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Shndërrimi drejt (`rgb_to_yuv_512` dhe `rgba_to_yuv_1080p`): përdoren ngarkime vektoriale të grupeve me shumë pikselë dhe shumëzime-mbledhje me matrica në numra të plotë me pikë fikse; prapavija Native i bashkon ulësimet e ngjyrës nën NEON dhe AVX2
- Përgjithësim bilinear i kundërt (`yuv_to_rgb_512` dhe `yuv_to_rgba_1080p`): krahasohet me rrugën referuese `WebPPictureYUVAToARGB` në `libwebp`, duke ruajtur koherencën e bitëve të daljes BT.601
- Objekivi Wasm-GC zëvendëson prerjet me shumëzim pikë për pikë me kërkime në tabela LUT pa degëzim dhe zgjerim të vijave të skanimit, duke ruajtur njëkohësisht përcaktueshmërinë ndër platforma dhe shpejtësinë e ekzekutimit
