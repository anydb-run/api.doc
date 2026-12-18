Baseado en Apple M2 Max (ARM64 / macOS) e AMD Ryzen AI Max+ 395 (x86_64 / Linux), compárase o rendemento de lectura e escritura e de encapsulamento de `@buf.ByteBuf`, `@buf.ReadBuf` e da biblioteca estándar oficial de MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) baixo os obxectivos de compilación Native e Wasm-GC release:

![Comparación do rendemento entre buf de MoonBit e buffer da biblioteca estándar](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` e `push_u64_le_4k`: escritura continua de enteiros little-endian para comprobar a estratexia de ampliación dun único array e a sobrecarga de escritura da compactación de bytes en liña
- `push_bytes_64k` e `frame_mux_4k`: cubren a adición de fragmentos grandes, así como as rutas de reutilización para a concatenación de cabezais, os marcadores de posición e a reposición no lugar mediante `patch_uint32_le`
- `push_utf8_4k`: canal rápido para ASCII que copia directamente en lotes os bytes codificados, evitando o escaneo carácter a carácter e as ampliacións repetidas
- `find_byte_4k` e `find_crlf_4k`: `ReadBuf` emprega máscaras de bytes paralelas dentro das palabras mediante SWAR para detectar separadores, reducindo as decisións de bifurcación byte a byte
