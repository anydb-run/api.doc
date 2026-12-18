A' cleachdadh Apple M2 Max (ARM64 / macOS) agus AMD Ryzen AI Max+ 395 (x86_64 / Linux), coimeas a chur eadar `@buf.ByteBuf`, `@buf.ReadBuf` agus leabharlann àbhaisteach oifigeil MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) a thaobh toradh leughaidh, sgrìobhaidh is pasgaidh fo amasan Native agus Wasm-GC release:

![Coimeas toradh MoonBit buf agus leabharlann àbhaisteach buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` agus `push_u64_le_4k`: sgrìobhadh leantainneach de shlàn-àireamhan little-endian gus ro-innleachd leudachaidh aon bhàr agus cosgais-sgrìobhaidh phasgadh bhìodhan in-line a dhearbhadh
- `push_bytes_64k` agus `frame_mux_4k`: còmhdach cur-ris sliseagan mòra, a bharrachd air slighe ath-chleachdaidh `patch_uint32_le` airson ceannach a chur ri chèile, àiteachan-glèidhidh agus lànachadh in-situ
- `push_utf8_4k`: copachadh-bhuidheann dìreach de bhìodhan còdaichte tron t-slighe luath ASCII, a' seachnadh sgrùdadh caractar air leth agus leudachadh dùbailte
- `find_byte_4k` agus `find_crlf_4k`: cleachdaidh `ReadBuf` masc-bhìodhan taobh a-staigh facal SWAR gus sgaradairean a lorg co-shìnte, a' lùghdachadh breithneachaidhean-sgaoilidh gach bìod
