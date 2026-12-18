Kwa msingi wa Apple M2 Max (ARM64 / ARMv8 NEON) na AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), linganisha throughput ya `@color` na C `libwebp` katika kubadilishana RGB8 / RGBA8 na YUV420 na upsample ya chroma ya bilinear katika maazimio ya SD na HD:

![Ulinganisho wa throughput ya MoonBit color na C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Ubadilishaji wa mbele (`rgb_to_yuv_512` na `rgba_to_yuv_1080p`): hutumia kupakia vekta kwa vikundi vya pikseli mwingi na matrix multiply-add ya namba kamili za fixed-point; nyuma ya Native hujumuisha downsampling ya chroma chini ya NEON na AVX2
- Upsample ya bilinear ya kinyume (`yuv_to_rgb_512` na `yuv_to_rgba_1080p`): hulinganisha na njia ya marejeo ya `WebPPictureYUVAToARGB` katika `libwebp`, huku ikidumisha uthabiti wa biti ya tokezo la BT.601
- Lengo la Wasm-GC hutumia LUT isiyo na matawi na upanuzi wa scanline badala ya ukataji wa kuzidisha kwa kila pikseli, huku likisawazisha uthabiti wa kutegemea jukwaa na kasi ya utekelezaji
