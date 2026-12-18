Basert på Apple M2 Max (ARM64 / macOS) og AMD Ryzen AI Max+ 395 (x86_64 / Linux) sammenlignes lese-/skrive- og innpakningsthroughput for `@buf.ByteBuf`, `@buf.ReadBuf` og MoonBits offisielle standardbibliotek `@buffer.Buffer` (`moonbitlang/core/buffer`) under Native- og Wasm-GC-release-mål:

![Throughput-sammenligning mellom MoonBit buf og standardbibliotekets buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` og `push_u64_le_4k`: Kontinuerlig skriving av little-endian-heltall; tester utvidelsesstrategi for enkeltarray og skrivekostnaden ved inline byte-pakking
- `push_bytes_64k` og `frame_mux_4k`: Dekker tillegg av store skiver samt gjenbruksveiene for hodesammenføyning, plassholdere og på-plass-tilbakefylling med `patch_uint32_le`
- `push_utf8_4k`: ASCII-snilløpen kopierer kodede bytes direkte i partier for å unngå tegn-for-tegn-skaning og gjentatte utvidelser
- `find_byte_4k` og `find_crlf_4k`: `ReadBuf` bruker SWAR-baserte byte-masker innenfor ord for parallell detektering av skilletegn, og reduserer byte-for-byte grensedømming
