Remiantis Apple M2 Max (ARM64 / ARMv8 NEON) ir AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), palyginamas `@color` ir C `libwebp` pralaidumas atliekant RGB8 / RGBA8 ir YUV420 tarpusavio konvertavimą bei dvilinį chromos mastelio didinimą standartinės ir aukštos raiškos režimu:

![MoonBit color ir C libwebp pralaidumo palyginimas](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Tiesioginis konvertavimas (`rgb_to_yuv_512` ir `rgba_to_yuv_1080p`): taikomas kelių pikselių grupių vektorinis įkėlimas bei sveikojo skaičiaus fiksuotojo kablelio matricinis daugybos-sudedimas; natyvinis galinis skyrius NEON ir AVX2 režimuose apjungia chromos mastelio mažinimą
- Atvirkštinis dvilinis mastelio didinimas (`yuv_to_rgb_512` ir `yuv_to_rgba_1080p`): palyginimas su `libwebp` referenciniu keliu `WebPPictureYUVAToARGB`, išlaikant BT.601 išvesties bitų suderinamumą
- Wasm-GC tikslui, vietoj po pikselio atliekamo daugybos ir irkimo taikomas nulinio šakojimo LUT lentelinė paieška bei skenavimo eilutės išskleidimas, derinant tarpplatforminį determinizmą ir vykdymo spartą
