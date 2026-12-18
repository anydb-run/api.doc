Basant-se en Apple M2 Max (ARM64 / macOS) i AMD Ryzen AI Max+ 395 (x86_64 / Linux), es compara, sota els objectius Native i Wasm-GC release, el rendiment de lectura i escriptura i l'encapsulament de `@buf.ByteBuf`, `@buf.ReadBuf` i la biblioteca estàndard oficial de MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`):

![Comparativa del rendiment entre buf de MoonBit i buffer de la biblioteca estàndard](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` i `push_u64_le_4k`: escriptura contínua d'inters en format little-endian per comprovar l'estratègia d'ampliació d'un únic array i la sobrecàrrega d'escriptura de l'empaquetatge inline de bytes
- `push_bytes_64k` i `frame_mux_4k`: cobreixen l'afegida de trossos grans de slices, així com la reutilització de la ruta de concatenació d'encapçaments, espais reservats i reposició in situ de `patch_uint32_le`
- `push_utf8_4k`: el canal ràpid per a ASCII copia directament en lots els bytes codificats, evitant l'escaneig caràcter a caràcter i les ampliacions repetides
- `find_byte_4k` i `find_crlf_4k`: `ReadBuf` utilitza màscares de bytes paral·leles dins de paraules mitjançant SWAR per detectar separadors, reduint les decisions condicionals byte a byte
