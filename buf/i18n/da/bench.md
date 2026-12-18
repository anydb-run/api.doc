På Apple M2 Max (ARM64 / macOS) og AMD Ryzen AI Max+ 395 (x86_64 / Linux) sammenlignes læse-/skrive- og indpakningsgennemstrømning for `@buf.ByteBuf`, `@buf.ReadBuf` og MoonBits officielle standardbibliotek `@buffer.Buffer` (`moonbitlang/core/buffer`) under Native- og Wasm-GC-release-målene:

![Sammenligning af gennemstrømning mellem MoonBit buf og standardbibliotekets buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` og `push_u64_le_4k`: Kontinuerlig skrivning af små-endian-heltal for at teste udvidelsesstrategien for en enkelt array samt skriveomkostningerne ved inline-bytepakning
- `push_bytes_64k` og `frame_mux_4k`: Dækker tilføjelse af store slices samt genbrug af stierne for header-foranstilling, pladsholdning og genindsættelse på stedet med `patch_uint32_le`
- `push_utf8_4k`: Den hurtige ASCII-kanal kopierer kodede bytes i batches direkte og undgår skanning tegn for tegn samt gentagen udvidelse
- `find_byte_4k` og `find_crlf_4k`: `ReadBuf` bruger SWAR-baserede byte-masker til parallel søgning efter adskillelses tegn inden for et ord, hvilket reducerer bytevis grenbetingelser
