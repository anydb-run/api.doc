Op basis van Apple M2 Max (ARM64 / macOS) en AMD Ryzen AI Max+ 395 (x86_64 / Linux) wordt onder de Native- en Wasm-GC-release-doelen de lees-, schrijf- en inkapselingsdoorvoer vergeleken van `@buf.ByteBuf`, `@buf.ReadBuf` en de officiële MoonBit-standaardbibliotheek `@buffer.Buffer` (`moonbitlang/core/buffer`):

![Vergelijking van de doorvoer van MoonBit buf en de standaardbibliotheek buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` en `push_u64_le_4k`: opeenvolgend schrijven van little-endian gehele getallen om de uitbreidingsstrategie van een enkele array en de schrijfoverhead van inline byte-packing te toetsen
- `push_bytes_64k` en `frame_mux_4k`: dekt het toevoegen van grote slice-blokken, evenals het hergebruikspad voor header-concatenatie, placeholders en terugschrijven op de oorspronkelijke positie via `patch_uint32_le`
- `push_utf8_4k`: de snelle ASCII-route kopieert coderingsbytes direct in batches, waardoor teken-voor-teken scannen en herhaaldelijk uitbreiden worden vermeden
- `find_byte_4k` en `find_crlf_4k`: `ReadBuf` gebruikt SWAR-bitmaskering binnen woorden om scheidingstekens parallel te detecteren, wat het aantal takbestellingen per byte verminderd
