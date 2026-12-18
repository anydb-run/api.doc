Basado en Apple M2 Max (ARM64 / macOS) y AMD Ryzen AI Max+ 395 (x86_64 / Linux), se comparan el rendimiento de lectura/escritura y encapsulación de `@buf.ByteBuf`, `@buf.ReadBuf` y la biblioteca estándar oficial de MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) bajo los objetivos de compilación Native y Wasm-GC release:

![Comparación del rendimiento de MoonBit buf y la biblioteca estándar buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` y `push_u64_le_4k`: escritura consecutiva de enteros little-endian, para verificar la estrategia de expansión de un solo array y la sobrecarga de escritura al empaquetar bytes de forma inline
- `push_bytes_64k` y `frame_mux_4k`: cubren la adición de grandes bloques de slices, así como la ruta de reutilización de la concatenación de cabeceras, los marcadores de posición y la reescritura in situ de `patch_uint32_le`
- `push_utf8_4k`: canal rápido para ASCII que copia directamente en lote los bytes codificados, evitando el escaneo carácter a carácter y las expansiones redundantes
- `find_byte_4k` y `find_crlf_4k`: `ReadBuf` emplea máscaras de bytes paralelas dentro de palabras mediante SWAR para detectar delimitadores, reduciendo las decisiones de ramificación byte a byte
