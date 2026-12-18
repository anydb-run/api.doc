# color/bench

ชุดทดสอบประสิทธิภาพการแปลงพื้นที่สี RGB/RGBA และ YUV420 วัด throughput การเข้ารหัสและถอดรหัสของ [color](https://github.com/anydb-run/api/tree/main/color) และเปรียบเทียบกับ implementation อ้างอิงแบบ native C ของ `libwebp`。

## วิธีใช้งาน

รัน benchmark MoonBit บน Native หรือ Wasm-GC：

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

คอมไพล์และรันโปรแกรมอ้างอิง `libwebp` C พร้อมรัน benchmark เปรียบเทียบของ MoonBit：

```bash
bun ./color/bench/script/run.js
```

ดูตัวอย่างหรือสร้างกราฟ SVG เปรียบเทียบ รวมถึงรัน performance profiling：

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## รายการที่ประเมิน

- `rgb_to_yuv_512`：การเข้ารหัสแปลง RGB24 เป็น YUV420 planar ที่ความละเอียดปานกลาง (512×384)
- `rgba_to_yuv_1080p`：การเข้ารหัสแปลง RGBA32 เป็น YUV420 planar ที่ความละเอียด Full HD (1920×1080)
- `yuv_to_rgb_512`：การถอดรหัสแปลง YUV420 กลับเป็น RGB24 ที่ความละเอียดปานกลาง (512×384)
- `yuv_to_rgba_1080p`：การถอดรหัสแปลง YUV420 กลับเป็น RGBA32 ที่ความละเอียด Full HD (1920×1080)
