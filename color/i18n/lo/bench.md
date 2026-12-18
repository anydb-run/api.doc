ອີງໃສ່ Apple M2 Max（ARM64 / ARMv8 NEON） ແລະ AMD Ryzen AI Max+ 395（x86_64 / AVX2 + AVX-512） ປຽບທຽບ throughput ຂອງ `@color` ກັບ C `libwebp` ໃນການແປງໄປມາລະຫວ່າງ RGB8 / RGBA8 ກັບ YUV420 ພ້ອມການ upscale ໄຄຣົມັກແບບ bilinear ທັງໃນຄວາມລະອຽດ SD ແລະ HD:

![ປຽບທຽບ throughput ຂອງ MoonBit color ກັບ C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- ການແປງທາງໜ້າ（`rgb_to_yuv_512` ແລະ `rgba_to_yuv_1080p`）: ໃຊ້ການໂຫຼດເວັກເຕີຮ່ຽມຫຼາຍພິກເຊລ ພ້ອມ MAC ແບບ integer fixed-point, Native backend ລວມ chroma downsample ເຂົ້າກັນພາຍໃຕ້ NEON ແລະ AVX2
- ການ upscale ໄຄຣົມັກແບບ bilinear ທາງກັບ（`yuv_to_rgb_512` ແລະ `yuv_to_rgba_1080p`）: ປຽບທຽບກັບເສັ້ນທາງອ້າງອີງ `WebPPictureYUVAToARGB` ໃນ `libwebp`, ໂດຍຮັກສາຄວາມສອດຄ່ອງຂອງບິດຜົນໄດ້ອອກ BT.601
- ເປົ້າໝາຍ Wasm-GC ໃຊ້ LUT ແບບ zero-branch ພ້ອມການຂະຫຍາຍແຕ່ລະແຖວສະແກນ ເພື່ອແທນທີ່ການຄູນແລະ clamp ເທື່ອລະພິກເຊລ, ເຊິ່ງສົມດຸນທັງຄວາມແນ່ນອນຂ້າມແພລດຟອມ ແລະ ຄວາມໄວໃນການດຳເນີນງານ
