Basert på Apple M2 Max (ARM64 / ARMv8 NEON) og AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), sammenlignes gjennomstrømningen til `@color` og C `libwebp` ved gjensidig konvertering mellom RGB8 / RGBA8 og YUV420 samt bilineær oppsampling av krominans ved standard- og høyoppløselighet:

![Sammenligning av gjennomstrømning mellom MoonBit color og C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Direkte konvertering (`rgb_to_yuv_512` og `rgba_to_yuv_1080p`): bruker vektorlasting av flere piksler i grupper samt matrisemultiplikasjon og -addisjon med heltallsfasttall. Native-backendene slår sammen krominansnedsampling under NEON og AVX2
- Omvendt bilineær oppsampling (`yuv_to_rgb_512` og `yuv_to_rgba_1080p`): sammenlignes med referansestien `WebPPictureYUVAToARGB` i `libwebp`, med bevart bitkonsistens i BT.601-utdata
- Wasm-GC-målet erstatter pikselvis multiplikasjon og avskjæring med greningsfrie LUT-oppslag og utvidede skannelinjer, noe som ivaretar både plattformuavhengig determinisme og kjørehastighet
