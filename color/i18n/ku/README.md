# color

Pirtûkxaneyek ji bo kodkirin û vekodkirina wêneyan e ku veguheztina boşahiya rengan a BT.601 û mezinkirina nimûneya kroma ya duxetî pêk tîne; li gorî paşendan, ARMv8 NEON û x86_64 AVX2 / AVX-512 (belavkirina dema xebitandinê ya Native), Wasm SIMD128 û lêgerîna LUT ya bê-şax (Wasm-GC / JS) bi awayekî cuda têne çalakkirin, û derketinên hemû hedefan ji aliyê bitan ve yek in。

Veguheztina RGB8 / RGBA8 bo YUV420-ya li gorî blokên makro rastkirî (`rgb_to_yuv420`, `rgba_to_yuv420`), vegerandina RGB8 / RGBA8 bi mezinkirina nimûneya kroma ya duxetî ji YUV420-ya tevahiya çarçoveyê û rêz bi rêz (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), herwiha amûrên qutkirina têrbûnê û hesabkirina ronahiyê dihewîne。

## Nimûneya bikaranînê

Di `moon.pkg` de bixin nav:

```moonbit
import {
  "anydb/api/color",
}
```

Wêneyekî RGB8 bo planên YUV420 kod bikin, paşê bi mezinkirina nimûneyê wî vegerînin RGBA8:

```moonbit
// Têketina RGB8 û planên derketina Y/U/V amade bikin
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 veguherînin û planên YUV420 tijî bikin
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Bi mezinkirina nimûneya kroma ya duxetî pîkselên RGBA8 vegerînin (Alpha bi 0xFF tê tijîkirin)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Ravekirina navgînan

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: qutkirina têrbûnê ya hejmarên tam bo navbera `[0, 255]` û hesabkirina ronahiya BT.601 studio-swing ji bo pîkselekê
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: veguheztina RGB8 / RGBA8 ya kompakt an bi gavdirêjahî bo planên Y/U/V yên ku qeraxên wan li gorî blokên makro hatine dagirtin
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: mezinkirina nimûneya kroma ya duxetî ya tevahiya çarçoveya YUV420 û veguheztina wê bo RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: vegerandina RGB8 / RGBA8 bi mezinkirina nimûneyê ya herikbar a rêz bi rêz, bi bikaranîna naveroka kroma ya jor û jêr

## Nirxandina performansê

${ ./bench.md }

Koda çavkaniya nirxandinê û skrîptên xêzkirinê li [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) hene。
