Li ser Apple M2 Max (ARM64 / macOS) û AMD Ryzen AI Max+ 395 (x86_64 / Linux), di hedefên Native û Wasm-GC release de berawirdkirina leza xwendin-nivîsandin û pakêtkirina `@buf.ByteBuf`, `@buf.ReadBuf` û pirtûkxaneya standarda fermî ya MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) tê kirin:

![Berawirdkirina leza buf-a MoonBit û buffer-a pirtûkxaneya standard](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` û `push_u64_le_4k`: nivîsandina berdewam a hejmarên tam ên little-endian, ceribandina stratejiya berfirehkirina yek-arrê û lêçûna nivîsandinê ya pakêtkirina byte-an a inline
- `push_bytes_64k` û `frame_mux_4k`: dorpêşandina zêdekirina parçeyên mezin, herwiha rêyên ji nû ve bikaranîna pêvekirina serê, cihgirtin û vegerandina cihê orîjînal bi `patch_uint32_le`
- `push_utf8_4k`: kanala bilez a ASCII rasterast byte-an ên kodkirî bi komî kopî dike, da ku skanîkirina karakter bi karakter û berfirehkirina dubare were dûr xistin
- `find_byte_4k` û `find_crlf_4k`: `ReadBuf` bi SWAR maskeyên byte-an ên di hundirê kelîmê de bi awayekî paralel ve digherînin, da ku biryarên şaxî yên byte bi byte kêm bike
