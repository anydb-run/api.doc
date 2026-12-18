# icode/bench

ຊຸດທົດສອບປະສິດທິພາບການເຊີຍຽລໄຊຂອງ MoonBit, ປຽບທຽບປະສິດທິພາບ ແລະ ຂະໜາດຂອງ `icode`, `moonbitlang/protobuf` ແລະ ຫ້ອງປະກອບມາດຕະຖານ `@json` ໃນຊຸດຂໍ້ມູນດຽວກັນ.

## ຊຸດຂໍ້ມູນທົດສອບ

- `log`: ລາຍການບັນທຶກການເຂົ້າເຖິງແບບມີໂຄງສ້າງ 10,000 ລາຍການ
- `mesh`: ເກຣດຈຸດຍອດສາມຫຼ່ຽມ 3D ຈຳນວນ 25,000 ຈຸດ
- `minecraft_savedata`: ໄຟລ໌ບັນທຶກຂໍ້ມູນຜູ້ຫຼິ້ນທີ່ມີໂຄງສ້າງເຊິ່ງກັນແລະກັນເລິກ 500 ໄຟລ໌
- `mk48`: ເຟຣມອັບເດດອັນຕະວະ ແລະ ພູມສັນຖານແບບສົດ 1,000 ເຟຣມ

## ການດຳເນີນການປະເມີນ

ດຳເນີນການທົດສອບປະສິດທິພາບແບບ release ແຍກກັນໃນໂໝດ Native ແລະ Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

ທົດສອບ round-trip ການເຊີຍຽລໄຊ-ແຖບເຊີຍຽລໄຊ ທັງໝົດ ແລະ ການທົດສອບ smoke `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## ການວິເຄາະປະສິດທິພາບ ແລະ ການສ້າງແຜນພາບ

ເກັບຕົວຢ່າງຈຸດຮ້ອນຈາກ Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

ສົ່ງອອກໂຄດກາງແບບຂໍ້ຄວາມ (WAT) ຂອງ Wasm-GC ເພື່ອວິເຄາະການ inline ແລະ ການກວດກາຂອບເຂດ:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

ເບິ່ງຕົວຢ່າງໃນທ້ອງຖິ່ນ ຫຼື ອັບໂຫຼດແຜນພາບ SVG ທີ່ປຽບທຽບ 3 ຫ້ອງປະກອບ ແລະ ອັບເດດເອກະສານການປະເມີນ:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
