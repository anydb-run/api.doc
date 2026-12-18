Stèidhichte air Apple M2 Max (ARM64 / ARMv8 NEON) agus AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), dèan coimeas eadar `@color` agus C `libwebp` a thaobh sruthadh ann an gluasad eadar RGB8 / RGBA8 agus YUV420, agus sàmhachd-chromatais dà-loidhneach, aig rùn stannardach agus àrd-rùn:

![Coimeas sruthadh eadar MoonBit color agus C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Gluasad adhartach (`rgb_to_yuv_512` agus `rgba_to_yuv_1080p`): cleachd luchdadh vectarach ioma-phicteil ann an grùpaichean agus iomadachadh-suim maitris le àireamhan slàn ciallach; aig an àrd-ùrlar dùthchasach, co-aonaichidh sàmhachd-chromatais sìos fo NEON agus AVX2
- Sàmhachd suas dà-loidhneach ais-thionndaidh (`yuv_to_rgb_512` agus `yuv_to_rgba_1080p`): dèan coimeas ris an t-slighe iomraidh `WebPPictureYUVAToARGB` ann an `libwebp`, a' cumail air co-ionannachd bhìodach a' chuir-bhualaidh BT.601
- Tha an targaid Wasm-GC a' cur LUT gun sgaoileadh agus leudachadh loidhne-sgrùdaidh an àite iomadachadh is gearradh gach picteilinn, a' cumail ri cinnteachd thar àrd-ùrlaran agus luaths nan gnìomhan aig an aon àm
