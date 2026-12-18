Op grond van Apple M2 Max (ARM64 / macOS) en AMD Ryzen AI Max+ 395 (x86_64 / Linux), word die lees-/skryf- en inkapselingsdeurset van `@buf.ByteBuf`, `@buf.ReadBuf` en MoonBit se amptelike standaardbibliotheek `@buffer.Buffer` (`moonbitlang/core/buffer`) onder die Native- en Wasm-GC-release-doelwitte vergelyk:

![Vergelyking van deurset tussen MoonBit se buf en die standaardbibliotheek se buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` en `push_u64_le_4k`: Skryf aaneenlopende little-endian-heelgetalle in om die enkelarray-uitbreidingsstrategie en die skryfoorhead van ingelynde bytepakking te toets
- `push_bytes_64k` en `frame_mux_4k`: Bedek die byvoeging van groot snitte, asook die hergebruikspad vir kopassemblage, plekhouer en ooplaas-vul van `patch_uint32_le`
- `push_utf8_4k`: Die vinnige ASCII-kanaal kopieer koderingsbyte direk in groepe, sonder om per karakter te skandeer of herhaaldelik uit te brei
- `find_byte_4k` en `find_crlf_4k`: `ReadBuf` gebruik 'n SWAR-binne-woord byte-masker om skeiders parallel op te spoor, wat die aantal takbeslissings per byte verminder
