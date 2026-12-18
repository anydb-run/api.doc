Ar sail Apple M2 Max (ARM64 / ARMv8 NEON) ac AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), cymhariaeth cynnyrch rhwng `@color` a `libwebp` C ar gyfer trawsnewid rhwng RGB8 / RGBA8 a YUV420 ac uwch-samplu cromatig dwbl-linear dan ddatrysiadau safonol ac uchel:

![Cymhariaeth cynnyrch rhwng MoonBit color a libwebp C](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Trawsnewid blaen (`rgb_to_yuv_512` a `rgba_to_yuv_1080p`): defnyddir llwytho fectorol grwpiau o ficseli a lluosi-cyffwrdd matricsau cyfanrifol â phwynt sefydlog; mae'r cefndir Native yn cyfuno is-samplu cromatig dan NEON ac AVX2
- Uwch-samplu dwbl-linear ôl (`yuv_to_rgb_512` a `yuv_to_rgba_1080p`): cymhariaeth â llwybr cyfeiriadol `WebPPictureYUVAToARGB` yn `libwebp`, gan gynnal cysondeb bitiau allbwn BT.601
- Mae'r targed Wasm-GC yn disodli clipio lluosogi pob ficsel â chwedli tabl LUT di-fanc a adleddu llinellau sganio, gan gydbwyso bendroddrwydd a chyflymder gweithrediad ar draws platfformau
