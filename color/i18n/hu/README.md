# color

Képkódolási és -dekódolási célokra szánt BT.601 színter-átalakítást és bilineáris krominancia-felbontás-növelést biztosító könyvtár; háttérrendszerenként külön-külön aktiválja az ARMv8 NEON-t és az x86_64 AVX2 / AVX-512-t (natív futásidős kiszolgálás), valamint a Wasm SIMD128-at és a nullágazású LUT-keresést (Wasm-GC / JS), minden célplatformon azonos bitméretű kimenettel.

Tartalmaz RGB8 / RGBA8 átalakítást makróblokkig igazított YUV420 formátumba (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 teljes képkocka és soronkénti bilineáris krominancia-felbontás-növeléssel végzett RGB8 / RGBA8 visszaalakítást (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), valamint szaturációs lecsatolási és fényesség-számítási segédeszközöket.

## Használati példa

Beillesztés a `moon.pkg` fájlba:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 kép kódolása YUV420 síkokba, majd felbontás-növeléssel visszaalakítása RGBA8 formátumba:

```moonbit
// RGB8 bemenet és Y/U/V kimeneti síkok előkészítése
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 átalakítása és a YUV420 síkok kitöltése
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// RGBA8 pixelek visszaalakítása bilineáris krominancia-felbontás-növeléssel (az Alpha érték 0xFF-re kerül)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Interfészi leírás

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: egészértékű szaturációs lecsatolás `[0, 255]` tartományra, valamint egyetlen pixel BT.601 stúdió-swing fényességének kiszámítása
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: tömörített vagy lépésközzel ellátott RGB8 / RGBA8 átalakítása makróblokk-széleken kitöltött Y/U/V síkokká
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: teljes képkocka YUV420 képből bilineáris krominancia-felbontás-növeléssel RGB8 / RGBA8 átalakítás
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: soronkénti, a felső és alsó krominancia-kontextust figyelembe vevő folyamatos felbontás-növeléssel végzett RGB8 / RGBA8 visszaalakítás

## Teljesítményértékelés

${ ./bench.md }

Az értékelés forráskódja és grafikonkészítő szkriptje: [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
