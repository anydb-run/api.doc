Kwa kutegemea Apple M2 Max (ARM64 / macOS) na AMD Ryzen AI Max+ 395 (x86_64 / Linux), chini ya malengo ya Native na Wasm-GC release, tulinganishe utendaji wa kusoma, kuandika na ufungashaji wa `@buf.ByteBuf`, `@buf.ReadBuf` na kituo cha rasmi cha MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`):

![Linganisho la utendaji wa buf ya MoonBit na buffer ya kituo cha rasmi](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` na `push_u64_le_4k`: kuandika kwa mfululizo nambari kamili za little-endi, kukagua mkakati wa kupanua array moja na gharama ya uandikaji wa kupakia baiti kwa njia ya inline
- `push_bytes_64k` na `frame_mux_4k`: kufichua kuongeza sehemu kubwa za data, pamoja na njia ya kutumia tena ya kuunganisha vichwa, kuweka nafasi, na kurejesha data mahali pake kwa `patch_uint32_le`
- `push_utf8_4k`: njia ya haraka ya ASCII inayokopa moja kwa moja kwa kundi baiti zilizotungwa, kutorodhesha kusanya kila herufi na kupanua nafasi tena tena
- `find_byte_4k` na `find_crlf_4k`: `ReadBuf` hutumia SWAR kugundua alama za kutenganisha kwa sambamba ndani ya neno mmoja kwa maski ya baiti, kupunguza uamuzi wa tawi kwa kila baiti
