Apple M2 Max (ARM64 / ARMv8 NEON) ja AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) alusel võrreldakse `@color` ja C `libwebp` läbilaskevõimet standard- ja kõrglahutuses RGB8 / RGBA8 ning YUV420 vastastikuse muundamise ja bilineaarse kromaatilise ülesproovimise korral:

![MoonBit color ja C libwebp läbilaskevõime võrdlus](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Otsene muundus (`rgb_to_yuv_512` ja `rgba_to_yuv_1080p`): kasutatakse mitme piksli rühmitatud vektorlaadimist ja täisarvulise fikseerpunkti maatrikskorrutisi-liitmisi; Native tagaots ühendab NEON-i ja AVX2 korral kromaatilise allaproovimise
- Tagasisuunaline bilineaarne ülesproovimine (`yuv_to_rgb_512` ja `yuv_to_rgba_1080p`): võrreldakse `libwebp`-is asuva `WebPPictureYUVAToARGB` referentsirajaga, säilitades BT.601 väljundi bitide konsistentsi
- Wasm-GC sihtmärgil asendatakse harudeta LUT-otsing ja skannimisjoonte rullimine pikslihaaval korrutamist ja kärpimist, et tagada nii platvormidevaheline kindlus kui ka täitmiskiirus
