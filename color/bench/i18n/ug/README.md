# color/bench

RGB/RGBA بىلەن YUV420 رەڭ بوشلۇقى ئۆزئارا ئايلاندۇرۇش ئىقتىدارىنى سېلىشتۈرۈش ئۆلچەملىك توپلىمى؛ [color](https://github.com/anydb-run/api/tree/main/color) نىڭ كودلاش ۋە كوددىن چىقىرىش سىرپىياتىنى ئۆلچەپ، `libwebp` نىڭ C تىلىدىكى ئەسلى مەلۇمات نۇسخىسى بىلەن سېلىشتۇرىدۇ.

## ئىجرا قىلىش ئۇسۇلى

Native ياكى Wasm-GC مۇھىتىدا MoonBit ئۆلچەملىك سىناقلىرىنى ئىجرا قىلىش:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` نىڭ C تىلىدىكى مەلۇمات پروگراممىسىنى كومپىلياتسىيە قىلىپ ئىجرا قىلىش ۋە MoonBit سېلىشتۇرۇش ئۆلچەملىك سىنىقىنى يۈرگۈزۈش:

```bash
bun ./color/bench/script/run.js
```

سېلىشتۇرۇش SVG گرافىكىنى ئالدىن كۆرۈش ياكى ھاسىل قىلىش، شۇنداقلا ئىقتىدار تەھلىلىنى يۈرگۈزۈش:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## باھالاش تۈرلىرى

- `rgb_to_yuv_512`: ئوتتۇرا ھالەتلىك ئېنىقلىقتىكى (512×384) RGB24 نى YUV420 تەكشىلىك كودىغا ئايلاندۇرۇش
- `rgba_to_yuv_1080p`: تولۇق يۇقىرى ئېنىقلىقتىكى (1920×1080) RGBA32 نى YUV420 تەكشىلىك كودىغا ئايلاندۇرۇش
- `yuv_to_rgb_512`: ئوتتۇرا ھالەتلىك ئېنىقلىقتىكى (512×384) YUV420 نى RGB24 كە قايتۇرۇپ ئايلاندۇرۇش
- `yuv_to_rgba_1080p`: تولۇق يۇقىرى ئېنىقلىقتىكى (1920×1080) YUV420 نى RGBA32 كە قايتۇرۇپ ئايلاندۇرۇش
