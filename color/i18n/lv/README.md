# color

BT.601 krāsu telpas pārveidošanas un bilineārās hromatiskās interpolācijas uzaugstinašanas bibliotēka attēlu kodēšanai un atkodēšanai, kurā atkarībā no backenda tiek aktivizēti ARMv8 NEON un x86_64 AVX2 / AVX-512 (izplatīšana Native izpildlaikā), Wasm SIMD128 un zaru neizmantojoša LUT tabulas meklēšana (Wasm-GC / JS); katra mērķa platformas iznākums ir bitu identisks.

Ietver RGB8 / RGBA8 pārveidošanu uz makroblokiem izlīdzinātu YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 pilna kadra un rindu pa rindai bilineārās hromatiskās interpolācijas uzaugstinašanas atjaunošanu RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), kā arī piesātinājuma apgriešanas un spilgtuma aprēķina rīkus.

## Lietošanas piemērs

Pievienojiet `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kodējiet RGB8 attēlu YUV420 plaknē un pēc tam uzaugstainiet, atjaunojot to RGBA8 formātā:

```moonbit
// Sagatavojiet RGB8 ievadi un Y/U/V izvades plaknes
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Pārveidojiet RGB8 un aizpildiet YUV420 plaknes
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Atjaunojiet RGBA8 pikseļus, izmantojot bilineāro hromatiskās interpolācijas uzaugstinašanu (Alpha aizpildīts ar 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Saskarnes apraksts

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: veselskaitļu piesātinājuma apgriešana diapazonā `[0, 255]` un viena pikseļa BT.601 studio-swing spilgtuma aprēķins
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: kompakta vai ar soļa lielumu RGB8 / RGBA8 pārveidošana Y/U/V plaknēs ar makrobloku malu aizpildīšanu
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: pilna kadra YUV420 bilineārās hromatiskās interpolācijas uzaugstinašana, pārveidojot par RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: rindu pa rindai strāvas uzaugstinašana, izmantojot gan augšējo, gan apakšējo hromatiskās interpolācijas kontekstu, lai atjaunotu RGB8 / RGBA8

## Veiktspējas novērtējums

${ ./bench.md }

Novērtējuma avotkods un grafiku veidošanas skripts pieejams [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
