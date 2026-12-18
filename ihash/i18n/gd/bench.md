Stèidhichte air Apple M2 Max (ARM64 / ARMv8 Crypto) agus AMD Ryzen AI Max+ 395 (x86_64 / AVX-512 VAES + AES-NI), coimeas a dhèanamh eadar `@ihash`, Rust [ihash](https://github.com/u220/ihash) agus `@builtin.Hasher` ann am leabharlann àbhaisteach MoonBit a thaobh toradh le postan de dhiofar mheudan agus lìonadh sruth-euchailleach CTR:

![Coimeas toraidh eadar ihash MoonBit, ihash Rust agus an leabharlann àbhaisteach](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- Eadar-ama nam puist ghoirid (`hash_16b` gu `hash_256b`): prìomh-thomhas air cosgais stèidhichte nan dòighean-gairm, ullachadh frèam-stack agus aon chuairt de fhilleadh AES
- Eadar-ama nam puist mheadhanach is mòra (`hash_1k` gu `hash_1m`): bidh an t-amas Native a' cleachdadh lìonraidh pharaleileach stiùiridhean cridheachan ioma-sheanail gus blocaichean-inntrigidh a fhilleadh, a' cur an teannachd as motha de ruigsinn-cuimhne agus deicòdachaidh gu feum
- `stream_1m`: measadh a dhèanamh air toradh a-mach `Stream::fill` nuair a nì e sruth-euchailleach AES-CTR a gineadh gu buil le stiùiridhean cridheachan
- Anns an t-amas Wasm-GC, ruithidh e cur-a-maiche T-Table AES gun sgeòil-earrann, a' dèanamh cinnteach gu bheil e co-ionann bit air bit ri cur-a-maiche tagrais Native agus Rust
