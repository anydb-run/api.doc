Med Apple M2 Max (ARM64 / macOS) och AMD Ryzen AI Max+ 395 (x86_64 / Linux) som bas jämförs läs-/skrivprestanda och inkapslingsgenomströmning för `@buf.ByteBuf`, `@buf.ReadBuf` samt Moonbits officiella standardbibliotek `@buffer.Buffer` (`moonbitlang/core/buffer`) under Native- respektive Wasm-GC-release-mål:

![Genomströmning: MoonBit buf mot standardbibliotekets buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` och `push_u64_le_4k`: kontinuerlig skrivning av little-endian-heltal för att testa expansionsstrategin för enstaka array samt skrivoverhead vid inline-packing av bytes
- `push_bytes_64k` och `frame_mux_4k`: täcker tillägg av stora slice-block samt återanvändningsvägar för huvudkonkatenation, platshållare och återfyllnad på plats via `patch_uint32_le`
- `push_utf8_4k`: ASCII-snabbväg kopierar direkt kodade bytes i batch, undviker teckenvis skanning och upprepad expansion
- `find_byte_4k` och `find_crlf_4k`: `ReadBuf` använder SWAR-baserad byte-mask inom ord för parallell detektering av avgränsare, vilket minskar byte-för-byte-grenbeslut
