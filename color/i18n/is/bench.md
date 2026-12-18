Með Apple M2 Max (ARM64 / ARMv8 NEON) og AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) er borið saman gegnumstreymi `@color` og C `libwebp` við umbreytingu á milli RGB8 / RGBA8 og YUV420 við staðlaða og háskerpuupplausn, auk tvílínulegrar uppræsingar litastofns:

![Samanburður á gegnumstreymi MoonBit color og C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Beinar umbreytingar (`rgb_to_yuv_512` og `rgba_to_yuv_1080p`): Notaðir eru vektarhleðslur fyrir hópa myndlita og heiltölumargföldun-fylgissögn í fastakommu; Native-bakendinn sameinar niðursýningu litastofns undir NEON og AVX2
- Öfug tvílínuleg uppræsing (`yuv_to_rgb_512` og `yuv_to_rgba_1080p`): Borið er saman við viðmiðunarleiðina `WebPPictureYUVAToARGB` í `libwebp`, með viðhaldi bitasamkvæmni í BT.601-útgangi
- Wasm-GC-markmiðið notar greinlausa LUT-leit og útfærslu línurétta í stað margföldunar og skerðingar fyrir hvern lit, og jafnvegur þar með staðfestni milli vettvanga og afköst
