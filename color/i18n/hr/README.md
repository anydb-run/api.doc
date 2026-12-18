# color

Knjižnica za BT.601 pretvorbu prostora boja i bilinarno uvećavanje kromatske komponente u kodiranju/dekodiranju slika; prema backendu uključuje ARMv8 NEON i x86_64 AVX2 / AVX-512 (Native distribucija u runtime-u), Wasm SIMD128 i LUT pretraživanje bez grananja (Wasm-GC / JS); svi targeti daju bitno identičan izlaz.

Uključuje pretvorbu RGB8 / RGBA8 u makro-blok poravnati YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 cijeli okvir i red-po-red bilinarni kromatski upscaling za obnovu RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), te alate za zasićeno odsijecanje i izračun svjetline.

## Primjeri uporabe

Uvedite u `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kodirajte RGB8 sliku u YUV420 ravnine, zatim uvećajte za povratak RGBA8:

```moonbit
// Priprema RGB8 ulaza i Y/U/V izlaznih ravnina
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Pretvorba RGB8 i popunjavanje YUV420 ravnina
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Bilinarni kromatski upscaling za obnovu RGBA8 piksela (Alpha popunjen s 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Specifikacija sučelja

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: cjelobrojno zasićeno odsijecanje na `[0, 255]`, te izračun svjetline pojedinog piksela po BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: kompaktni ili s korakom RGB8 / RGBA8 pretvorba u Y/U/V ravnine s popunjavanjem rubova makro-bloka
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: cijeli okvir YUV420 bilinarni kromatski upscaling u RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: red-po-red strujni upscaling s gornjim i donjim kromatskim kontekstom za obnovu RGB8 / RGBA8

## Evaluacija performansi

${ ./bench.md }

Izvorni kod evaluacije i skripte za crtanje grafikonâ potražite u [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
