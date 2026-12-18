Apple M2 Maxilla (ARM64 / macOS) ja AMD Ryzen AI Max+ 395:ssä (x86_64 / Linux) vertaillaan Native- ja Wasm-GC-release-kohteissa `@buf.ByteBuf`-, `@buf.ReadBuf`- ja MoonBitin virallisen standardikirjaston `@buffer.Buffer`-moduulin (`moonbitlang/core/buffer`) luku-, kirjoitus- ja kapseloitustehokkuutta:

![MoonBitin buf-moduulin ja standardikirjaston buffer-moduulin tehokkuusvertailu](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` ja `push_u64_le_4k`: peräkkäiset little-endian-kokonaislukujen kirjoittaminen, yhden taulukon laajennusstrategian ja inline-tavupakkauksen kirjoituskustannusten tarkistus
- `push_bytes_64k` ja `frame_mux_4k`: kattavat suuren lohkon lisäyksen sekä pään yhdistämisen, paikanvarauksen ja `patch_uint32_le`:n kautta tapahtuvan paikallisen uudelleenkirjoituksen uudelleenkäyttöpolun
- `push_utf8_4k`: ASCII-nopeuskanava kopioi koodatut tavut erissä suoraan, välttäen merkki kerrallaan tehtävän skannaamisen ja toistuvat laajennukset
- `find_byte_4k` ja `find_crlf_4k`: `ReadBuf` käyttää SWAR-tavumaskien rinnakkaisetsintää sanan sisällä erottimien paikantamiseen, vähentäen tavutavultaan tehtäviä haarautumistarkistuksia
