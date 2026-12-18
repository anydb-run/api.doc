ອີງໃສ່ Apple M2 Max（ARM64 / ARMv8 NEON） ແລະ AMD Ryzen AI Max+ 395（x86_64 / AVX-512F+BW + AVX2），ປຽບທຽບ throughput ຂອງ `@blake3` ກັບ `blake3` ຂອງ Rust ທາງການ ແລະ [b3_tree](https://github.com/u220/b3_tree) ໃນການປ້ອນຂໍ້ມູນແບບຕໍ່ເນື່ອງ, ຕົ້ນໄມ້ຍ່ອຍແບບແບ່ງບລັອກ（`hash_blocks`） ແລະ ການລວມໂນດແມ່（`merge_root`）:

![ການປຽບທຽບ throughput ຂອງ MoonBit blake3, Rust blake3 ແລະ b3_tree](https://x-0.kdns.fr/ilJj_1HjSSNLbRQfhG_t2M7qvvQVeTb41cpkQTyBi6Q)

- ຂໍ້ຄວາມສັ້ນ（`hash_64b` ຫາ `hash_1k`）: ເສັ້ນທາງລີຈິສເຕີແບບສະເກລາໃນບລັອກດຽວບີບອັດໂດຍກົງ, ເພື່ອຫຼີກລ່ຽງຄວາມລ່າງຊ້າຈາກການຈັດສັນຊ່ວງເວລາ ແລະ ການໂຫຼດຂໍ້ມູນ SIMD
- ຫຼາຍບລັອກ ແລະ ຂໍ້ຄວາມຂະໜາດໃຫຍ່（`hash_16k` ຫາ `hash_4m`）: ເປົ້າໝາຍ Native ຈະແຈກຢາຍໄປຍັງເຄີເນວບີບອັດຫຼາຍບລັອກແບບຂະບວນພ້ອມຂອງ ARMv8 NEON ຫຼື x86 AVX2 / AVX-512 ຕາມຄວາມສາມາດຂອງໂປຣເຊັດເຊີໃນຂະນະ runtime
- `hash_blocks_4m` ແລະ `merge_root`: ປະເມີນ throughput ຂອງການແບ່ງ Merkle subtree ເປັນຂະໜາດຄົງທີ່ ແລະ ການລວມໂຕສະຫຼຸບ root ແບບເພີ່ມເຕີມ, ຜົນລັບຕ້ອງສອດຄ່ອງລະດັບບາຍທຶກກັບຂໍ້ກຳນົດຂອງ `b3_tree`
- ເປົ້າໝາຍ Wasm-GC ໃຊ້ເສັ້ນທາງລີຈິສເຕີແບບສະເກລາ, ເຊິ່ງສົມດຸນທັງການພົດພາຂ້າມ platform ແລະ ຄວາມສອດຄ່ອງຂອງຜົນລັບ
