# color

رەسىم كودلاش-چۈشەندۈرۈشكە قارىتىلغان BT.601 رەڭ بوشلۇقى ئايلاندۇرۇش ۋە ئىككى تەرەپلىك سىزىقلىق كروما چوڭايتىش كۇتۈمى؛ ھەر بىر backend ئۈچۈن ARMv8 NEON بىلەن x86_64 AVX2 / AVX-512 (Native ۋاقىتلىق تارقىتىش)، Wasm SIMD128 بىلەن نۆل تارماق LUT جەدۋەل ئىزدىتىش (Wasm-GC / JS) قوزغىتىلغان، ھەر بىر نۇقتا چىقىم بىتلەر ئوخشاش.

RGB8 / RGBA8 نى ماكرولۇق ماسلاشتۇرۇلغان YUV420 غا ئايلاندۇرۇش (`rgb_to_yuv420`، `rgba_to_yuv420`)، YUV420 پۈتۈن چۈشۈرۈش ۋە قاتار بويىچە ئىككى تەرەپلىك سىزىقلىق كروما چوڭايتىش ئارقىلىق RGB8 / RGBA8 قا قايتۇرۇش (`yuv420_to_rgb`، `yuv420_to_rgba`، `yuv420_fancy_row_to_rgb`، `yuv420_fancy_row_to_rgba`)، شۇنداقلا تويۇنۇش چەكلەش ۋە يورۇقلۇق ھېسابلاش قوراللارى.

## ئىشلىتىش مىسالى

`moon.pkg` ئىچىدە كىرگۈزۈش:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 رەسىمنى YUV420 تەكشىلىككە كودلاپ، ئاندىن چوڭايتىش ئارقىلىق RGBA8 غا قايتۇرۇش:

```moonbit
// RGB8 كىرگۈزۈش ۋە Y/U/V چىقىش تەكشىلىكلىرىنى تەييارلاش
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 نى ئايلاندۇرۇپ YUV420 تەكشىلىكلىرىنى تولدۇرۇش
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// ئىككى تەرەپلىك سىزىقلىق كروما چوڭايتىش ئارقىلىق RGBA8 پىكسىللەرنى قايتۇرۇش (Alpha قىممىتى 0xFF دەپ تولدۇرۇلىدۇ)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## كېسىنما چۈشەندۈرۈشى

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`：پۈتۈن ساننى `[0, 255]` دائىرىسىگە چەكلەش ۋە يەككە پىكسېل BT.601 studio-swing يورۇقلۇق ھېسابلاش
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`：يېپىشقاق ياكى قەدەملىك RGB8 / RGBA8 نى ماكرولۇق چەك تولدۇرۇلغان Y/U/V تەكشىلىكلىرىگە ئايلاندۇرۇش
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：پۈتۈن چۈشۈرۈش YUV420 نى ئىككى تەرەپلىك سىزىقلىق كروما چوڭايتىش ئارقىلىق RGB8 / RGBA8 غا ئايلاندۇرۇش
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：قاتار بويىچە يۇقىرى-تۆۋەن كروما مەزمۇنىنى ئىشلىتىپ ئېقىملىق چوڭايتىش ئارقىلىق RGB8 / RGBA8 قا قايتۇرۇش

## ئىش دەلىللىشى

${ ./bench.md }

ئىش دەلىللىش مەنبە كودى ۋە گرافىك سىزىش سۇپىسكرىپتى [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) ئىچىدە.
