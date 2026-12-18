Apple M2 Max (ARM64 / macOS) eta AMD Ryzen AI Max+ 395 (x86_64 / Linux) plataformaetan, Native eta Wasm-GC release helburuetan, `@buf.ByteBuf`, `@buf.ReadBuf` eta MoonBiten estandar-liburutegi ofizialaren `@buffer.Buffer` (`moonbitlang/core/buffer`) konparatu dira irakurketa-, idazketa- eta enkapsulazio-zabaltasunaren aldetik:

![MoonBit buf eta estandar-liburutegiko bufferren zabaltasunaren konparazioa](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` eta `push_u64_le_4k`: little-endian zenbaki osoak jarraian idazteko probak, array bakarreko hedapen-estrategiaren eta byteak inlinean konprimatzearen idazketa-gastua egiaztatzeko
- `push_bytes_64k` eta `frame_mux_4k`: slice handiak gainidaztean gehitzeko estalkia, baita buruaren konkatena, bektore-erreserba eta `patch_uint32_le` bidez jatorrizko kokalekuan berriro betetzeko bidearen berrerabilera ere
- `push_utf8_4k`: ASCIIren bide azkarra erabiliz, kode-byteak taldeka kopiatu zuzenean, karaktere bakoitza eskaneatzea eta hedapen berrizkarak saihesteko
- `find_byte_4k` eta `find_crlf_4k`: `ReadBuf`-ek SWAR bidez hitz barruko byte-maskarak erabiltzen ditu bereizleak paraleloki detektatzeko, byte bakoitzaren adarkatze-baldintzak murrizteko
