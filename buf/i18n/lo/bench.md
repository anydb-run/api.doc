ອີງໃສ່ Apple M2 Max（ARM64 / macOS） ແລະ AMD Ryzen AI Max+ 395（x86_64 / Linux），ທຽບທຽບຜົນຜະລິດການອ່ານ-ຂຽນ ແລະ ການຫໍ່ຫໍ່ຂອງ `@buf.ByteBuf`、`@buf.ReadBuf` ແລະ `@buffer.Buffer` ຈາກຫ້ອງສະໝຸດມາດຕະຖານທາງການຂອງ MoonBit（`moonbitlang/core/buffer`） ພາຍໃຕ້ເປົ້າໝາຍ Native ແລະ Wasm-GC release：

![ການທຽບທຽບຜົນຜະລິດລະຫວ່າງ MoonBit buf ແລະ buffer ຈາກຫ້ອງສະໝຸດມາດຕະຖານ](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` ແລະ `push_u64_le_4k`：ຂຽນເຕັມລະບຽບ little-endian ແບບຕໍ່ເນື່ອງ ເພື່ອກວດສອບຍຸດທະສາດການຂະຫຍາຍອາເຣໜ່ວຍດຽວ ແລະ ຄ່າໃຊ້ຈ່າຍການຂຽນຂອງການຈັດຊຸດບາຍຕ໌ແບບ inline
- `push_bytes_64k` ແລະ `frame_mux_4k`：ຄອບຄຸມການຕໍ່ເພີ່ມ slice ຂະໜາດໃຫຍ່ ແລະ ເສັ້ນທາງການນຳໃຊ້ຊ້ຳໃນການຕໍ່ສ່ວນຫົວ, ການສຳຮອງບ່ອນ ແລະ ກັບຄືນຂໍ້ມູນສູ່ບ່ອນເດີມ `patch_uint32_le`
- `push_utf8_4k`：ຊ່ອງທາງໄວ ASCII ກັອບປີ້ບາຍຕ໌ທີ່ເຂົ້າລະຫັດແບບເປັນກຸ່ມໂດຍກົງ ຫຼີກລ່ຽງການສະແກນເທື່ອລະຕົວອັກສອນ ແລະ ການຂະຫຍາຍອາເຣຊ້ຳ
- `find_byte_4k` ແລະ `find_crlf_4k`：`ReadBuf` ໃຊ້ SWAR ກວດຫາຕົວແຍກແບບປະຕິບັດພ້ອມດ້ວຍ byte mask ພາຍໃນ word ເພື່ອຫຼຸດການຕັດສິນດ້ວຍ branch ເທື່ອລະບາຍຕ໌
