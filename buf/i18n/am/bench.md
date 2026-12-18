በ Apple M2 Max（ARM64 / macOS）እና AMD Ryzen AI Max+ 395（x86_64 / Linux） ላይ፣ በ Native እና Wasm-GC release ዒላማዎች ሥር `@buf.ByteBuf`፣ `@buf.ReadBuf` እና የMoonBit ይፋዊ መደበኛ ላይብረሪ `@buffer.Buffer`（`moonbitlang/core/buffer`） የንባብ/ጽሑፍ እና የመያዣ አፈጻጸምን ይነጻጸራል፦

![የMoonBit buf እና መደበኛ ላይብረሪ buffer አፈጻጸም ንጽጽር](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` እና `push_u64_le_4k`፦ ተከታታይ የትንሽ-መለኪያ ኢንቲጀር ጽሑፍን፣ የአንድ አሬይ መስፋፊያ ስትራቴጂን እና የቀጥታ ባይት ማሸጊያ ጽሑፍ ወጪን ይፈትሻል
- `push_bytes_64k` እና `frame_mux_4k`፦ የትልቅ ሰሊስ ክፍል መጨመርን እንዲሁም የራስ ማገናዘብ፣ ቦታ ማስጠበቅ እና በቦታው ላይ `patch_uint32_le`ን በመልሶ ማሞላትን ያጠቃልራል
- `push_utf8_4k`፦ የASCII ፈጣን መንገድ በቡድን በቀጥታ የኢንኮዲንግ ባይቶችን ይቀዳል፣ በየፊደል ማፈላለግንና ደጋግሞታዊ መስፋፊያን ያስወግዳል
- `find_byte_4k` እና `find_crlf_4k`፦ `ReadBuf` የSWARን በመጠቀም በቃል ውስጥ ባይት ማስኬሪ በተደራራቢነት መለያዎችን ይፈልጋል፣ በየባይቱን የቅርንጫፍ ምርጫ ይቀንሳል
