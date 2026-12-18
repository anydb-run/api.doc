Auf Basis von Apple M2 Max (ARM64 / ARMv8 NEON) und AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) – Durchsatzvergleich von `@color` und C `libwebp` für die bidirektionale Konvertierung zwischen RGB8 / RGBA8 und YUV420 sowie bilineares Chroma-Upsampling bei SD- und HD-Auflösung:

![Durchsatzvergleich von MoonBit color und C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Vorwärtskonvertierung (`rgb_to_yuv_512` und `rgba_to_yuv_1080p`): Vektorisierte Ladung mehrerer Pixel in Gruppen sowie ganzzahlige Festkomma-Matrix-Multizykladdition; das Native-Backend kombiniert das Chroma-Downsampling unter NEON und AVX2
- Rückwärtige bilineare Interpolation (`yuv_to_rgb_512` und `yuv_to_rgba_1080p`): Im Vergleich zum Referenzpfad `WebPPictureYUVAToARGB` in `libwebp`, wobei die Bitkonsistenz der BT.601-Ausgabe beibehalten wird
- Das Wasm-GC-Ziel ersetzt die pixelweise Multiplikation und das Clipping durch eine null-branchende LUT-Nachschlagesuche und Scanline-Entfaltung, um sowohl plattformübergreifende Deterministik als auch Ausführungsgeschwindigkeit zu gewährleisten
