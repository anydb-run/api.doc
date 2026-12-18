# ihash/bench

ຊຸດເຄື່ອງມືວັດແທກປະສິດທິພາບສຳລັບຟັງຊັນແຮຊໄວທີ່ບໍ່ແມ່ນການເຂົ້າລັບ ແລະ ການສ້າງກະແສກູນຈຳລອງ, ປຽບທຽບປະລິມານການປະມວນຜົນຂອງ [ihash](https://github.com/anydb-run/api/tree/main/ihash) ກັບ `Hasher` ໃນຫ້ອງປະກອບມາດຕະຖານຂອງ MoonBit ແລະ ຕົວຢ່າງການນຳສະເໜີຂອງ Rust.

## ວິທີການດຳເນີນການ

ດຳເນີນການວັດແທກປະສິດທິພາບ release ໃນ Native ຫຼື Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

ດຳເນີນການປຽບທຽບກັບກຸ່ມຄວບຄຸມ Rust ແລະ ການປະເມີນລວມຂ້າມເປົ້າໝາຍຂອງ MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

ສະແດງຕົວຢ່າງ ຫຼື ສ້າງແຜນພາບ SVG ສຳລັບການປຽບທຽບ, ແລະ ດຳເນີນການວິເຄາະປະສິດທິພາບ:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## ຫົວຂໍ້ການປະເມີນ

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: ປຽບທຽບປະລິມານການປະມວນຜົນຂອງຜົນສະຫຼຸບລະຫວ່າງ `@ihash.hash64` ແລະ `Hasher` ຈາກຫ້ອງປະກອບມາດຕະຖານ ເມື່ອໃຊ້ຂໍ້ມູນອິນພຸດທີ່ມີຄວາມຍາວເປັນໄບຕ໌ແຕກຕ່າງກັນ
- `stream_1m`: ປະລິມານການປະມວນຜົນຂອງ `@ihash.Stream::fill` ໃນການສ້າງກະແສກູນຈຳລອງປອມແປງຕໍ່ເນື່ອງ 1 MiB
