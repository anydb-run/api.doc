Na temelju Apple M2 Max (ARM64 / ARMv8 NEON) i AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), usporedba propusnosti `@color` i C `libwebp` pri međusobnoj pretvorbi RGB8 / RGBA8 i YUV420 te bilinearnom uzlaznom uzorkovanju krominantnih komponenti u standardnoj i visokoj razlučivosti:

![Usporedba propusnosti MoonBit color i C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Izravna pretvorba (`rgb_to_yuv_512` i `rgba_to_yuv_1080p`): koristi grupno učitavanje vektora više piksela te matrično množenje i zbrajanje s cjelobrojnim fiksnim zarezom, a Native backend spaja poduzorkovanje krominantnih komponenti na NEON-u i AVX2-u
- Obrnuto bilinearno uzlazno uzorkovanje (`yuv_to_rgb_512` i `yuv_to_rgba_1080p`): usporedba s referentnom putanjom `WebPPictureYUVAToARGB` u `libwebp`, uz očuvanje bitne dosljednosti izlaza prema BT.601
- Cilj Wasm-GC zamjenjuje množenje i odsijecanje po pikselu tablicama pretraživanja bez grananja i proširenjem po skeniranim linijama, istodobno osiguravajući platformsku neovisnost i brzinu izvršavanja
