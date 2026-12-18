# blake3/bench

ຊຸດທົດສອບປະສິດທິພາບຂອງ BLAKE3 ສຳລັບການຫາຮາຊ໌ແບບຄລິບໂຕແລະການລວມຕົ້ນໄມ້ຍ່ອຍແບບແບ່ງກ້ອນ, ວັດແທກຜ່ານພາບຂໍ້ມູນຂ້າມເປົ້າໝາຍ ແລະ ປຽບທຽບກັບ `blake3` ແລະ `b3_tree` ຂອງ Rust ເວີຊັນທາງການ.

ຫ້ອງປະກອບຫຼັກຢູ່ທີ່ [blake3](https://github.com/anydb-run/api/tree/main/blake3), ສ່ວນເຄື່ອງມືທົດສອບປະສິດທິພາບສາກົນຢູ່ທີ່ [bench](https://github.com/anydb-run/api/tree/main/bench).

## ວິທີການເຮັດວຽກ

ເຮັດວຽກທົດສອບປະສິດທິພາບເວີຊັນ release ໃຕ້ Native ຫຼື Wasm-GC (ສົ່ງຜົນເປັນຕົວຊີ້ວັດ JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

ເຮັດວຽກກຸ່ມປຽບທຽບຂອງ Rust ແລະ ການທົດສອບລວມຂ້າມເປົ້າໝາຍຂອງ MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

ສະແດງຕົວຢ່າງໃນທ້ອງຖິ່ນ ຫຼື ສ້າງແຜນພາບ SVG ເພື່ອປຽບທຽບ, ພ້ອມທັງເຮັດວຽກເກັບຕົວຢ່າງຈຸດທີ່ໃຊ້ຊັບພະຍາກອນສູງ ແລະ ວິເຄາະ WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## ຂໍ້ມູນທີ່ທົດສອບ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: ຜ່ານພາບຂໍ້ມູນຕໍ່ເທື່ອຂອງ `@blake3.hash` ໃນຂະໜາດຂໍ້ມູນເຂົ້າທີ່ແຕກຕ່າງກັນ
- `hash_blocks_4m`: ເວລາທີ່ `@blake3.hash_blocks` ໃຊ້ໃນການສົ່ງຜົນຮາຊ໌ຂອງກ້ອນຍ່ອຍທັງໝົດຈາກຂໍ້ມູນກ້ອນໃຫຍ່
- `merge_root`: ເວລາທີ່ `@blake3.merge_root` ໃຊ້ໃນການລວມຕົ້ນໄມ້ Merkle ຈາກຕົວຢ່າງຂອງກ້ອນຍ່ອຍ
