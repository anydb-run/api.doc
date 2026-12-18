Apple M2 Max (ARM64 / macOS) සහ AMD Ryzen AI Max+ 395 (x86_64 / Linux) මත, Native සහ Wasm-GC release ඉලක්ක යටතේ `@buf.ByteBuf`, `@buf.ReadBuf` සහ MoonBit නිල ප්‍රමිත ලයිබ්‍රරියේ `@buffer.Buffer` (`moonbitlang/core/buffer`) අතර කියවීම/ලිවීම සහ ඇසුරුම් කිරීමේ තැපලු සංසන්දනය:

![MoonBit buf සහ ප්‍රමිත ලයිබ්‍රරියේ buffer තැපලු සංසන්දනය](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` සහ `push_u64_le_4k`: අඛණ්ඩ ලෙස little-endian පූර්ණ සංඛ්‍යා ලිවීම; තනි ඇරේ ප්‍රසාරණ උපායය සහ අන්තර්ගත බයිට් පැකේජනයේ ලේඛන වියදම පරීක්ෂා කිරීම
- `push_bytes_64k` සහ `frame_mux_4k`: විශාල slice කොටස් ඇමුණුම්, හෙඩර් සංයෝජනය, ස්ථාන ආරක්ෂණය සහ මුල් ස්ථානයේ `patch_uint32_le` ප්‍රතිපුරණය ආදී ප්‍රයෝජනවත් මාර්ග ආවරණය
- `push_utf8_4k`: ASCII වේග මාර්ගයෙන් කේතනය කළ බයිට් සෘජුවම කණ්ඩායම් ලෙස පිටපත් කිරීම; අක්ෂරයෙන් අක්ෂරය ස්කෑන් කිරීම සහ නැවත නැවත ප්‍රසාරණය වැළැක්වීම
- `find_byte_4k` සහ `find_crlf_4k`: `ReadBuf` SWAR වචනය-ඇතුළත බයිට් මාස්ක් භාවිතයෙන් වෙන්කරන්නන් සමාන්තරව සොයා බැලීම, බයිට්-පාදක ශාඛා තීරණ අඩු කිරීම
