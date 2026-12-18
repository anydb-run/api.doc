Baseret på Apple M2 Max (ARM64 / ARMv8 NEON) og AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) sammenlignes gennemstrømningen for `@color` og C `libwebp` ved gensidig konvertering mellem RGB8 / RGBA8 og YUV420 samt bilineær farveupsampling i standard- og højopløsning:

![Sammenligning af gennemstrømning mellem MoonBit color og C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Direkte konvertering (`rgb_to_yuv_512` og `rgba_to_yuv_1080p`): Anvender vektorindlæsning af flere pixels i grupper samt fastdecimal-heltalsmatrix-MAC; Native-backend'en samler farveunder sampling under NEON og AVX2
- Omvendt bilineær upsampling (`yuv_to_rgb_512` og `yuv_to_rgba_1080p`): Sammenligning med referencestien `WebPPictureYUVAToARGB` i `libwebp` med bevarelse af bitkonsistens for BT.601-output
- Wasm-GC-målet erstatter multiplikation og beskæring per pixel med en grenfri LUT-opslagstabel og udvidelse af skannelinjer, og kombinerer thus platforms-uafhængig determinisme med kørehastighed
