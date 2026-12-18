# color

Kuvien koodaukseen ja dekoodaukseen tarkoitettu BT.601-väriavaruuden muunnos- ja bilineaarinen kromin ylinäytteenottokirjasto, joka taustajärjestelmittäin käyttää ARMv8 NEONia ja x86_64 AVX2 / AVX-512:tä (jaettuna Native-runtime-ajossa), Wasm SIMD128:ää sekä haaroittumatonta LUT-hakutaulua (Wasm-GC / JS); kaikkien kohdekkeiden ulostulo on bittitarkasti sama.

Sisältää RGB8 / RGBA8 -muunnokset makrolohkoon kohdistetuiksi YUV420-tasoiksi (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420-täyskuvan ja rivikohtaisen bilineaarisen kromin ylinäytteenoton kautta palautetut RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`) sekä kylläisyyden rajausten ja kirkkauden laskennan työkalut.

## Käyttöesimerkki

Tuonti `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/color",
}
```

Koodaa RGB8-kuva YUV420-tasolle ja palauta ylinäytteenotolla RGBA8-muotoon:

```moonbit
// Valmistele RGB8-sisäänanto ja Y/U/V-ulosannot
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Muunna RGB8 ja täytä YUV420-tasot
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Palauta RGBA8-pikselit bilineaarisella kromin ylinäytteenotolla (Alpha täytettynä 0xFF:llä)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Käyttöliittymän seloste

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: kokonaislukuarvon rajaaminen välille `[0, 255]` sekä yhden pikselin BT.601 studio-swing -kirkkauden laskenta
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: kompaktin tai askelluvun mukaisen RGB8 / RGBA8 -muunnos makrolohkon reunoille täytetyiksi Y/U/V-tasoiksi
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: koko kuvan YUV420 bilineaarinen kromin ylinäytteenotto RGB8 / RGBA8-muotoon
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: rivikohtainen RGB8 / RGBA8-palautus virtaavasti ylemmän ja alemman kromikontekstin avulla

## Suorituskykyarvio

${ ./bench.md }

Arvioinnin lähdekoodi ja piirtoskripti löytyvät osoitteesta [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
