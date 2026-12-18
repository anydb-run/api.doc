# color/bench

RGB/RGBA და YUV420 ფერთა სივრცეების გარდაქმნის წარმადობის საბაზისო ტესტების ნაკრები; ზომავს [color](https://github.com/anydb-run/api/tree/main/color)-ის კოდირებისა და დეკოდირების გამტარუნარიანობას და ადარებს `libwebp`-ის C-ში დაწერილ ნატურალურ საცნობარო განხორციელებასთან.

## გაშვების წესი

გაუშვით MoonBit-ის საბაზისო ტესტები Native ან Wasm-GC რეჟიმში:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

კომპილირებით და გაუშვით `libwebp`-ის C-ში დაწერილი საცნობარო პროგრამა და ჩართეთ MoonBit-ის სადარაჯო საბაზისო ტესტი:

```bash
bun ./color/bench/script/run.js
```

წინასწარი ნახვა ან შედარებითი SVG დიაგრამების გენერირება, აგრეთვე წარმადობის პროფილირების გაშვება:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## შეფასების პროექტები

- `rgb_to_yuv_512`: საშუალო გარჩევადობის (512×384) RGB24-ის YUV420 პლანარულ კოდირებად გარდაქმნა
- `rgba_to_yuv_1080p`: სრული HD (1920×1080) RGBA32-ის YUV420 პლანარულ კოდირებად გარდაქმნა
- `yuv_to_rgb_512`: საშუალო გარჩევადობის (512×384) YUV420-ის RGB24-ად აღდგენა
- `yuv_to_rgba_1080p`: სრული HD (1920×1080) YUV420-ის RGBA32-ად აღდგენა
