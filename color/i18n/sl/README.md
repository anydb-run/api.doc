# color

Knjižnica za pretvorbo barvnega prostora BT.601 in dvolinijsko nadzorovanje barvnih komponent pri kodiranju in dekodiranju slik, ki glede na zaledni sistem omogoča ARMv8 NEON ter x86_64 AVX2 / AVX-512 (distribucija med izvajanjem v načinu Native), Wasm SIMD128 in brezvejno pregledovanje LUT (Wasm-GC / JS); vsi ciljni izhodi so bitno enaki.

Vključuje pretvorbo RGB8 / RGBA8 v makroblokovsko poravnani YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), dvolinijsko nadzorovanje barvnih komponent za polno sličico in po vrsticah za obnovitev RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`) ter orodja za omejitev presitosti in izračun svetlosti.

## Primer uporabe

Uvozite v `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kodirajte sliko RGB8 v ravnino YUV420, nato pa z nadzorovanjem obnovite v RGBA8:

```moonbit
// Pripravite vhod RGB8 in izhodne ravnine Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Pretvorite RGB8 in zapolnite ravnino YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Z dvolinijskim nadzorovanjem barvnih komponent obnovite slikovne točke RGBA8 (alfa se dopolni na 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Opis vmesnikov

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: celoštevilska omejitev na `[0, 255]` ter izračun svetlosti posamezne slikovne točke po BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: kompaktna ali s korakom podana pretvorba RGB8 / RGBA8 v ravnine Y/U/V z dopolnitvijo robov makroblokov
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: dvolinijsko nadzorovanje barvnih komponent za celotno sličico YUV420 ter pretvorba v RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: pretokovno nadzorovanje in obnovitev RGB8 / RGBA8 po vrsticah ob upoštevanju zgornjega in spodnjega konteksta barvnih komponent

## Meritve zmogljivosti

${ ./bench.md }

Viri meritev in skripte za risanje so na voljo v [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
