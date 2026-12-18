Surbaze de Apple M2 Max (ARM64 / macOS) kaj AMD Ryzen AI Max+ 395 (x86_64 / Linux), komparu la legan-skriban kaj enkapsigan trafluon de `@buf.ByteBuf`, `@buf.ReadBuf` kaj la oficiala norma biblioteko de MoonBit `@buffer.Buffer` (`moonbitlang/core/buffer`) sub la celoj Native kaj Wasm-GC release:

![Komparo de trafluo inter MoonBit buf kaj la norma biblioteko buffer](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` kaj `push_u64_le_4k`: sinsekvaj skriboj de malgrand-endaj entjeroj por kontroli la vastigopolitikon de unuopa tabelo kaj la skribokoston de enlinia bajta pakado
- `push_bytes_64k` kaj `frame_mux_4k`: kovras aldonadon de grandaj tranĉaĵoj, kaj la rekomatan vojon de `patch_uint32_le` por kapita kunmetado, rezervado kaj surloka plenigo
- `push_utf8_4k`: la rapida vojo por ASCII rekte amase kopias kodajn bajtojn, evitante ĉaraktan ĉe-skanadon kaj ripetajn vastigojn
- `find_byte_4k` kaj `find_crlf_4k`: `ReadBuf` uzas SWAR-bajtmaskadon ene de vorto por paralele detekti apartigilojn, reduktante bajton-post-bajtan branĉan komparadon
