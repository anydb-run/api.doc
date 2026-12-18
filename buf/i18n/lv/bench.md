Pamatā izmantojot Apple M2 Max (ARM64 / macOS) un AMD Ryzen AI Max+ 395 (x86_64 / Linux), Native un Wasm-GC release mērķos salīdzinot `@buf.ByteBuf`, `@buf.ReadBuf` un MoonBit oficiālās standarta bibliotēkas `@buffer.Buffer` (`moonbitlang/core/buffer`) lasīšanas/rakstīšanas un enkapsulācijas caurlaidi:

![MoonBit buf un standarta bibliotēkas buffer caurlaides spēju salīdzinājums](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` un `push_u64_le_4k`: secīga mazo endiānas veselo skaitļu rakstīšana, lai pārbaudītu viena masīva paplašināšanas stratēģijas un iekšējās baitu sakraušanas rakstīšanas izmaksas
- `push_bytes_64k` un `frame_mux_4k`: lielu šķēļu pievienošana, kā arī galviņas saskaņošanas, vietas aizpildīšanas un vietas aizstāšanas `patch_uint32_le` atkārtotas izmantošanas ceļš
- `push_utf8_4k`: ASCII ātrgaitas kanāls tieši masveidā kopē kodētās baitas, izvairoties no simbolu pa vienam skenēšanas un atkārtotas paplašināšanas
- `find_byte_4k` un `find_crlf_4k`: `ReadBuf` izmanto SWAR vārdā iekšējo baitu masku, lai paralēli noteiktu atdalītājus, samazinot pa baitam veicamo zaru nosacījumu pārbaudes
