Basandosi su Apple M2 Max (ARM64 / ARMv8 NEON) e AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), si confronta il throughput di `@color` e della C `libwebp` nella conversione reciproca RGB8 / RGBA8 ↔ YUV420 e nel campionamento ascendente bilineare della crominanza a risoluzioni standard e HD:

![Confronto del throughput tra MoonBit color e C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Conversione diretta (`rgb_to_yuv_512` e `rgba_to_yuv_1080p`): carichi vettoriali multi-pixel in gruppo e moltiplicazioni-accumulazioni matriciali a numeri interi in virgola fissa; il backend Native unisce il campionamento discendente della crominanza su NEON e AVX2
- Campionamento ascendente bilineare inverso (`yuv_to_rgb_512` e `yuv_to_rgba_1080p`): confronto con il percorso di riferimento `WebPPictureYUVAToARGB` in `libwebp`, mantenendo la coerenza dei bit di output BT.601
- Il target Wasm-GC sostituisce la moltiplicazione e il ritaglio pixel per pixel con tabelle di ricerca a zero rami e srotolamento delle scanline, garantendo al contempo determinismo cross-platform e velocità di esecuzione
