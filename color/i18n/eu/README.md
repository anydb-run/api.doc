# color

Irudiak kodetu eta deskodetzeko BT.601 kolore-espazioaren eraldaketa eta samplifikazio kromatiko bilinearreko liburutegia; atzealdearen arabera, ARMv8 NEON eta x86_64 AVX2 / AVX-512 (Native-n exekutatzean banatuta), Wasm SIMD128 eta adarrik gabeko LUT taula-bilaketak (Wasm-GC / JS) aktibatzen ditu, margo bakoitzeko irteerak bit-mailan berdinak izanda.

RGB8 / RGBA8 makro-blokeetara lerrokatutako YUV420ra eraldatzeak (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 fotograma osoa eta lerroz lerro samplifikazio kromatiko bilinearrekin RGB8 / RGBA8ra berreskuratzeak (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), baita asetu-tronkatze eta distira-kalkulurako tresnak ere.

## Erabilera-adibidea

`moon.pkg` fitxategian sartu:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 irudi bat YUV420 planoan kodetu, eta ondoren samplifikazio bidez RGBA8 gisa berreskuratu:

```moonbit
// Prestatu RGB8 sarrera eta Y/U/V irteera-planoak
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Eraldatu RGB8 eta bete YUV420 planoa
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Erabili samplifikazio kromatiko bilinearra RGBA8 pixelek berreskuratzeko (Alpha 0xFF-rekin beteta)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Interfazearen deskribapena

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: osoen asetu-tronkatzea `[0, 255]` tartean, eta pixel bakarreko BT.601 studio-swing distira-kalkulua
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: RGB8 / RGBA8 trinkoak edo urratsarekin, makro-blokeen ertzetara betetako Y/U/V planoetara eraldatzea
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: YUV420 fotograma osoaren samplifikazio kromatiko bilinearra RGB8 / RGBA8ra eraldatzea
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: lerroka goiko eta beheko kromatikoaren testuingurua konbinatuz, RGB8 / RGBA8 pixelek fluxu moduan samplifikatu eta berreskuratzea

## Errendimendu-ebaluazioa

${ ./bench.md }

Ebaluazio-kodearen eta grafikoetarako eskuizkribuen helbidea: [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
