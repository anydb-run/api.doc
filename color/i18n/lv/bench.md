Balstoties uz Apple M2 Max (ARM64 / ARMv8 NEON) un AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), tiek salīdzināta `@color` un C `libwebp` caurlaide standarta un augstas izšķirtspējas režīmos, veicot RGB8 / RGBA8 un YUV420 savstarpēju konvertēšanu, kā arī bilineāro hromatisko uzreizšādi:

![MoonBit color un C libwebp caurlaides salīdzinājums](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Tiešā konvertēšana (`rgb_to_yuv_512` un `rgba_to_yuv_1080p`): izmantota vairāku pikseļu grupu vektoru ielāde un veselo skaitļu fiksētā komata matricu reizināšana ar summēšanu; Native aizmugurē NEON un AVX2 gadījumos apvienota hromatisko zemizšķirtspējas interpolācija
- Apgrieztā bilineārā uzreizšāde (`yuv_to_rgb_512` un `yuv_to_rgba_1080p`): salīdzināta ar `libwebp` referencceļu `WebPPictureYUVAToARGB`, saglabājot BT.601 izvades bitu konsekvenci
- Wasm-GC mērķis aizstāj pikseļu pa pikseļam veiktas reizināšanas un apgriešanas operācijas ar nulles zaru LUT tabulu meklēšanu un skenējuma līniju izvirzīšanu, vienlaikus nodrošinot platformu neatkarīgu noteiktību un izpildes ātrumu
