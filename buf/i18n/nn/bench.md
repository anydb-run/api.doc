Basert på Apple M2 Max (ARM64 / macOS) og AMD Ryzen AI Max+ 395 (x86_64 / Linux), samanliknar vi lese-/skriv- og innpakningsgjennomputtninga for `@buf.ByteBuf`, `@buf.ReadBuf` og det offisielle MoonBit-standardbiblioteket `@buffer.Buffer` (`moonbitlang/core/buffer`) under Native- og Wasm-GC release-måla:

![Samanlikning av gjennomputtning mellom MoonBit buf og standardbibliotekets buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` og `push_u64_le_4k`: Kontinuerleg skriving av småendian-heiltal, testar utvidingsstrategien for einskildtabellar og skrivekostnaden ved inline-bytepakking
- `push_bytes_64k` og `frame_mux_4k`: Dekkjar tilføying av store skiveblokkar, samt gjenbruk av ruta for hovudføyling, plasshaldarar og tilbakefylling på stad med `patch_uint32_le`
- `push_utf8_4k`: ASCII-snarveg kopierer kodinga av byte direkte i partiar og unngår skanning av kvart teikn og gjenteken utviding
- `find_byte_4k` og `find_crlf_4k`: `ReadBuf` nyttar SWAR-basert parallell deteksjon av skiljeteikn med byte-masking innanfor ord og reduserer greiningsvurderingar for kvart byte
