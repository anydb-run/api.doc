Na podlagi Apple M2 Max (ARM64 / macOS) in AMD Ryzen AI Max+ 395 (x86_64 / Linux) primerjamo pri ciljih Native in Wasm-GC release prepustnost branja, pisanja in ovojnega ovijanja za `@buf.ByteBuf`, `@buf.ReadBuf` in uradno standardno knjižnico MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`):

![Primerjava prepustnosti med MoonBit buf in standardnim bufferjem](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` in `push_u64_le_4k`: zaporedno pisanje celih števil little-endian, s katerim preverjamo strategijo povečevanja ene tabele in strošek pisanja pri vgradnem pakiranju bajtov
- `push_bytes_64k` in `frame_mux_4k`: pokrivata dodajanje velikih rezin ter pot ponovne uporabe pri spajanju glav, rezerviranju mesta in vračanju na isto mesto z `patch_uint32_le`
- `push_utf8_4k`: hitra pot za ASCII neposredno v paketu kopira kodirane bajte, s čimer se izognemo pregledovanju znak za znakom in ponovnemu povečevanju
- `find_byte_4k` in `find_crlf_4k`: `ReadBuf` uporablja SWAR bajtne maske znotraj besede za vzporedno odkrivanje ločil, kar zmanjša vejitve pri preverjanju bajt za bajtom
