Na podstawie Apple M2 Max (ARM64 / ARMv8 NEON) i AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) porównano przepustowość `@color` i C `libwebp` przy wzajemnej konwersji RGB8 / RGBA8 ↔ YUV420 oraz dwuliniowym próbkowaniu chrominancji w górę w rozdzielczościach SD i HD:

![Porównanie przepustowości MoonBit color i C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Konwersja w przód (`rgb_to_yuv_512` i `rgba_to_yuv_1080p`): grupowe wektorowe ładowanie wielu pikseli oraz mnożenie-dodawanie macierzy w arytmetyce całkowitoprzecinkowej; backend natywny łączy próbkowanie chrominancji w dół przy NEON i AVX2
- W kierunku odwrotnym – dwuliniowe próbkowanie w górę (`yuv_to_rgb_512` i `yuv_to_rgba_1080p`): porównanie z referencyjną ścieżką `WebPPictureYUVAToARGB` w `libwebp`, z zachowaniem spójności bitowej wyjścia zgodnego z BT.601
- Cel Wasm-GC zastępuje mnożenie i obcinanie po pikselu tablicami LUT bez rozgałęzień oraz rozwinięciem po liniach skanowania, łączy determinizm międzyplatformowy z szybkością wykonania
