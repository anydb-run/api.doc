Na základe Apple M2 Max (ARM64 / macOS) a AMD Ryzen AI Max+ 395 (x86_64 / Linux), pri cieľoch Native a Wasm-GC release porovnanie priepustnosti čítania, zápisu a balenia `@buf.ByteBuf`, `@buf.ReadBuf` a oficiálnej štandardnej knižnice MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`):

![Porovnanie priepustnosti MoonBit buf a buffer zo štandardnej knižnice](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` a `push_u64_le_4k`: spojitý zápis celých čísel v little-endian formáte, overenie stratégie rozširovania jedného poľa a náklady na zápis pri inline balení bajtov
- `push_bytes_64k` a `frame_mux_4k`: doplnenie veľkých rezačov, prepájanie hlavičiek, rezervovanie miest a opätovné využitie cesty `patch_uint32_le` pri dopĺňaní na pôvodné miesto
- `push_utf8_4k`: priamy hromadný kopírovací kanál pre ASCII, ktorý sa vyhýba skenovaniu po znakoch a opakovanému rozširovaniu
- `find_byte_4k` a `find_crlf_4k`: `ReadBuf` využíva SWAR bitové masky v rámci slova na paralelné vyhľadávanie oddelovačov, čím sa znižuje počet vetvení pri po-bajtovom skenovaní
