Þar sem grundvallun er gerð á Apple M2 Max (ARM64 / macOS) og AMD Ryzen AI Max+ 395 (x86_64 / Linux) er borið saman afköst `@buf.ByteBuf`, `@buf.ReadBuf` og opinbera staðlafrumvarps MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) fyrir lestr, skrift og umbúnað, fyrir Native- og Wasm-GC-release-mið:

![Samanburður á afköstum MoonBit buf og buffer í staðlafrumvarpi](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` og `push_u64_le_4k`: samfelld skrift á little-endian-heiltölur til að meta skrifútreikning vegna stækkingar einstaks fylkis og innfelldrar bætningar baita
- `push_bytes_64k` og `frame_mux_4k`: yfirtaka við viðbót stórra skera, auk endurnýtingarleiða fyrir höfuðsamsetningu, staðgengi og endurskrift á staðnum með `patch_uint32_le`
- `push_utf8_4k`: bein hópkópiering kóðunarbaita í gegnum hraðbraut fyrir ASCII, án þess að skanna tákn fyrir tákn eða stækka ítrekað
- `find_byte_4k` og `find_crlf_4k`: `ReadBuf` notar SWAR-baitamaska innan orða til að leita að aðskiljendum samhliða og minnkar þannig greiningu með greinum fyrir hvert bait
