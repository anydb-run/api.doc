Apple M2 Max (ARM64 / macOS) va AMD Ryzen AI Max+ 395 (x86_64 / Linux) asosida, Native va Wasm-GC release maqsadlarida `@buf.ByteBuf`, `@buf.ReadBuf` hamda MoonBit rasmiy standart kutubxonasi `@buffer.Buffer` (`moonbitlang/core/buffer`) o‘qish-yozish va qadoqlash unumdorligini taqqoslash:

![MoonBit buf va standart kutubxona buffer unumdorligi taqqoslashi](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` va `push_u64_le_4k`: kichik-endian butun sonlarni ketma-ket yozish orqali yagona massiv kengaytirish strategiyasi hamda inline bayt qadoqlashdagi yozish xarajatini tekshirish
- `push_bytes_64k` va `frame_mux_4k`: katta hajmdagi slice‘larni qo‘shishni qamrab olish, shuningdek sarlavha yopishish, joy egallash va o‘rnida `patch_uint32_le` orqali to‘ldirish yo‘llaridan qayta foydalanish
- `push_utf8_4k`: ASCII uchun tezkor kanal orqali kodlangan baytlarni to‘g‘ridan-to‘g‘ri to‘plam holatida ko‘chirish, belgi-ma-belgi skanerlash va takroran kengaytirishdan saqlanish
- `find_byte_4k` va `find_crlf_4k`: `ReadBuf` SWAR yordamida so‘z ichidagi bayt niqoblari orqali ajratgichlarni parallel qidiradi, bayt-ma-bayt tarmoq tekshiruvlarni kamaytiradi
