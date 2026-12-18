Ar an bhunús Apple M2 Max (ARM64 / macOS) agus AMD Ryzen AI Max+ 395 (x86_64 / Linux), i dtosca Wasm-GC release agus Native, déantar comparáid tholltáin léim/scríbhne agus pacáistithe idir `@buf.ByteBuf`, `@buf.ReadBuf` agus `@buffer.Buffer` (leabharlann chaighdeánach oifigiúil MoonBit, `moonbitlang/core/buffer`)

![Comparáid tholltáin idir buf MoonBit agus buffer an leabharlainne chaighdeánaigh](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` agus `push_u64_le_4k`: sraith shlánuimhreacha little-endian á scríobh go leanúnach, chun straitéis leathnú arrachta aonair agus costas sgríobh pacáistithe beart inlíne a fhíorú
- `push_bytes_64k` agus `frame_mux_4k`: cur le mórshleamhnáin, chomh maith le comhcheangal ceann, áitchoimeád, agus conair athúsáide `patch_uint32_le` le hathfhillt in-situ
- `push_utf8_4k`: bealach tapa ASCII a chóipeálann baitéir códaithe go baisc dhíreach, ag seachaint scanadh carachtar ar charachtar agus leathnuithe iomarcacha
- `find_byte_4k` agus `find_crlf_4k`: úsáideann `ReadBuf` SWAR chun máscáil bhaitéar laistigh de fhocail a chur i bhfeidhm chun comharthaí scoilte a aimsiú go comhthráthach, rud a laghdaíonn cinnidh ghéagaithe ar bhaitéar ar bhaitéar
