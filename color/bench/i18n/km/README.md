# color/bench

ឈុតតេស្តស្តង់ដារសម្រាប់ប្រសិទ្ធភាពបម្លែងលំហពណ៌ RGB/RGBA និង YUV420 វាស់ស្ទង់បរិមាណការងារកូដ និងដកកូដរបស់ [color](https://github.com/anydb-run/api/tree/main/color) ហើយប្រៀបធៀបជាមួយការអនុវត្តយោងដើមជាភាសា C របស់ `libwebp`។

## របៀបដំណើរការ

ដំណើរការឈុតតេស្តស្តង់ដារ MoonBit ក្រោម Native ឬ Wasm-GC៖

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

កុំប៊ីល និងដំណើរការកម្មវិធីយោងជាភាសា C របស់ `libwebp` រួចបង្កើតឈុតតេស្តប្រៀបធៀប MoonBit៖

```bash
bun ./color/bench/script/run.js
```

មើលជាមុន ឬបង្កើតគំនូរតាង SVG ប្រៀបធៀប ព្រមទាំងដំណើរការការវិភាគប្រសិទ្ធភាព៖

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## ប្រធានបទវាយតម្លៃ

- `rgb_to_yuv_512`៖ ការកូដបម្លែង RGB24 ទៅ YUV420 ទម្រង់ប្លង់ នៅកម្រិតជំហានមធ្យម (512×384)
- `rgba_to_yuv_1080p`៖ ការកូដបម្លែង RGBA32 ទៅ YUV420 ទម្រង់ប្លង់ នៅកម្រិត Full HD (1920×1080)
- `yuv_to_rgb_512`៖ ការស្តារ YUV420 ទៅ RGB24 នៅកម្រិតជំហានមធ្យម (512×384)
- `yuv_to_rgba_1080p`៖ ការស្តារ YUV420 ទៅ RGBA32 នៅកម្រិត Full HD (1920×1080)
