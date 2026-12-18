# color

Bibliotecă de conversie a spațiului de culoare BT.601 și supraeșantionare liniară a crominanței, destinată codării și decodării de imagini, cu activare separată pe backend-uri: ARMv8 NEON și x86_64 AVX2 / AVX-512 (distribuire la rulare nativă), Wasm SIMD128 și căutare LUT fără ramificații (Wasm-GC / JS); toate țintele produc ieșiri identice la nivel de biți.

Include conversia RGB8 / RGBA8 în YUV420 aliniat la macroblocuri (`rgb_to_yuv420`, `rgba_to_yuv420`), restaurarea RGB8 / RGBA8 prin supraeșantionare liniară a crominanței pe cadru complet sau pe rânduri din YUV420 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), precum și instrumente pentru limitarea cu saturație și calculul luminozității.

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Codificați o imagine RGB8 în plane YUV420, apoi restaurați-o în RGBA8 prin supraeșantionare:

```moonbit
// Pregătiți intrarea RGB8 și planele de ieșire Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Convertește RGB8 și completează planele YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Restaurează pixelii RGBA8 prin supraeșantionare liniară a crominanței (Alpha completat cu 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Descrierea interfeței

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: limitare cu saturație a valorilor întregi la `[0, 255]` și calculul luminozității pe un pixel conform BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: conversia compactă sau cu pas de RGB8 / RGBA8 în plane Y/U/V completate la marginile de macrobloc
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: conversia întregului cadru YUV420 în RGB8 / RGBA8 prin supraeșantionare liniară a crominanței
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: restaurarea RGB8 / RGBA8 prin supraeșantionare în flux, pe rânduri, combinând contextul cromatic de deasupra și dedesubt

## Evaluare de performanță

${ ./bench.md }

Codul sursă pentru evaluare și scripturile de graficare se găsesc la [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
