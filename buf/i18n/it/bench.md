Confronto del throughput di lettura/scrittura e di incapsulamento di `@buf.ByteBuf`, `@buf.ReadBuf` e della libreria standard ufficiale di MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`), su Apple M2 Max (ARM64 / macOS) e AMD Ryzen AI Max+ 395 (x86_64 / Linux), con target Native e Wasm-GC release:

![Confronto del throughput tra buf di MoonBit e buffer della libreria standard](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` e `push_u64_le_4k`: scrittura consecutiva di interi little-endian per verificare la strategia di espansione del singolo array e il sovraccarico di scrittura derivante dall'impacchettamento inline dei byte
- `push_bytes_64k` e `frame_mux_4k`: copertura dell'aggiunta di grandi slice, nonché del percorso di riutilizzo per l'incollamento dell'intestazione, i segnaposto e la riscrittura in loco tramite `patch_uint32_le`
- `push_utf8_4k`: il canale rapido ASCII copia direttamente in blocco i byte codificati, evitando la scansione carattere per carattere e le espansioni ripetute
- `find_byte_4k` e `find_crlf_4k`: `ReadBuf` adotta maschere di byte parallele all'interno della parola tramite SWAR per il rilevamento dei separatori, riducendo le valutazioni condizionali byte per byte
