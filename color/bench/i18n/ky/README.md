# color/bench

RGB/RGBA жана YUV420 түс мейкиндиктерин өз ара которуунун өндүрүмдүүлүгүн баалоочу тесттик топтом; [color](https://github.com/anydb-run/api/tree/main/color) модулунун коддоо жана декоддоо өткөрүмдүүлүгүн өлчөп, аны `libwebp` C тилиндеги нативдик салыштырмалуу ишке ашыруу менен салыштырат.

## Иштетүү ыкмасы

Native же Wasm-GC режиминде MoonBit тесттерин иштетүү:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C тилиндеги салыштырмалуу программаны компиляциялап иштетүү жана MoonBit салыштырмалуу тесттерин жүргүзүү:

```bash
bun ./color/bench/script/run.js
```

Салыштырмалуу SVG диаграммаларын алдын ала көрүү же түзүү, ошондой эле өндүрүмдүүлүктү талдоо:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Баалоо долбоорлору

- `rgb_to_yuv_512`: орточо чечилиш (512×384)теги RGB24 форматын YUV420 тегиздик форматына коддоо
- `rgba_to_yuv_1080p`: толук жогорку чечилиш (1920×1080)теги RGBA32 форматын YUV420 тегиздик форматына коддоо
- `yuv_to_rgb_512`: орточо чечилиш (512×384)теги YUV420 форматын RGB24 форматына калыбына келтирүү
- `yuv_to_rgba_1080p`: толук жогорку чечилиш (1920×1080)теги YUV420 форматын RGBA32 форматына калыбына келтирүү
