# color/bench

ຊຸດທົດສອບປະສິດທິພາບການປ່ຽນພື້ນທີ່ສີ RGB/RGBA ແລະ YUV420, ວັດແທກປະລິມານການເຂົ້າລະຫັດ ແລະ ການຖອດລະຫັດຂອງ [color](https://github.com/anydb-run/api/tree/main/color), ແລະ ທຽບທຽບກັບການຈັດການອ້າງອີງພາສາ C ດັ້ງເດີມຂອງ `libwebp`.

## ວິທີການດຳເນີນງານ

ດຳເນີນການທົດສອບປະສິດທິພາບຂອງ MoonBit ພາຍໃຕ້ Native ຫຼື Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

ສ້າງແລະດຳເນີນໂປຣແກຣມອ້າງອີງພາສາ C `libwebp` ແລະ ດຳເນີນການທົດສອບປະສິດທິພາບທຽບທຽບຂອງ MoonBit:

```bash
bun ./color/bench/script/run.js
```

ສະແດງຕົວຢ່າງ ຫຼື ສ້າງແຜນພາບ SVG ສຳລັບການທຽບທຽບ, ແລະ ດຳເນີນການວິເຄາະປະສິດທິພາບ:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## ຂໍ້ມູນທີ່ປະເມີນ

- `rgb_to_yuv_512`: ການເຂົ້າລະຫັດແບບພື້ນຜິວ YUV420 ຈາກ RGB24 ທີ່ມີຄວາມລະອຽດລະດັບກາງ (512×384)
- `rgba_to_yuv_1080p`: ການເຂົ້າລະຫັດແບບພື້ນຜິວ YUV420 ຈາກ RGBA32 ທີ່ມີຄວາມລະອຽດ Full HD (1920×1080)
- `yuv_to_rgb_512`: ການຟື້ນຟູ RGB24 ຈາກ YUV420 ທີ່ມີຄວາມລະອຽດລະດັບກາງ (512×384)
- `yuv_to_rgba_1080p`: ການຟື້ນຟູ RGBA32 ຈາກ YUV420 ທີ່ມີຄວາມລະອຽດ Full HD (1920×1080)
