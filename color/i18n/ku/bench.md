Li ser bingeha Apple M2 Max (ARM64 / ARMv8 NEON) û AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), berawirdkirina berhemdariya `@color` û C `libwebp` di veguherandina dualî ya RGB8 / RGBA8 û YUV420 de, herwiha di nimûnegirtina bilindkirina kromatî ya du-xêzikî de, di rezolûsyonên standard û bilind de:

![Berawirdkirina berhemdariya MoonBit color û C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Veguherandina ber bi pêş ve (`rgb_to_yuv_512` û `rgba_to_yuv_1080p`): barandina vektorî ya komekî pikselan û zêdekirina çarpkirina matrîsê bi hejmarên tam ên xalî tê bikaranîn; paşxaneya Native di bin NEON û AVX2 de yekgirtina nimûnegirtina kêmkirina kromatî dikare
- Nimûnegirtina bilindkirina du-xêzikî ya berevajî (`yuv_to_rgb_512` û `yuv_to_rgba_1080p`): rêçala referansê ya `WebPPictureYUVAToARGB` di `libwebp` de tê berawirdkirin, û yekbûna bitên derketina BT.601 tê parastin
- Armaja Wasm-GC bi lêgerîna LUT ya bêşax û vekirina xetên skanê, şûna çarpkirin û qutkirina her pikselê digire; bi vî awayî hem diyarkirina çarçoveya çend-platformî û hem jî leza pêkanînê tê parastin
