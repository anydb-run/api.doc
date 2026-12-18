# color

BT.601-litrarrúmsbreytingar- og tvílínulegt litaruppræsingarbókasafn fyrir myndafylkjaþjöppun, með ARMv8 NEON og x86_64 AVX2 / AVX-512 (Native-keðjustundadreifingu), Wasm SIMD128 og greiningarlausri LUT-töfluleit (Wasm-GC / JS) virkjuðum aðskilið eftir bakenda; úttakið er bitasama í öllum markum.

Inniheldur umbreytingu úr RGB8 / RGBA8 yfir í makrablokkastilltan YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), tvílínulega litaruppræsingu úr YUV420 fyrir heilan rammann og línu af línu til að endurskapa RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), auk mettaðrar afskurðar og birtureikningsverkfæra.

## Notkunardæmi

Innifalið í `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Fylkjaðu RGB8-mynd yfir í YUV420-flöt og uppræstu hana síðan í RGBA8:

```moonbit
// Undirbúðu RGB8-inntak og Y/U/V-úttaksflata
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Umbreyttu RGB8 og fylltu YUV420-flöt
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Endurskapaðu RGBA8-stikla með tvílínulegri litaruppr
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Skýringar á viðmótum

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Heiltölumótun með afskurði niður á `[0, 255]`, auk útreiknings á birtu eins myndpunktar með BT.601 stúdíósviði
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Þjappaðar eða skrefbundnar RGB8 / RGBA8 gögn umbreytt í Y/U/V plan með jaðarfullingu stórblokkja
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Tvílínuleg uppræsing litagagna yfir heildarmynd YUV420 og umbreyting í RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Streymisuppræsing eftir röðum með litagögn fyrir ofan og neðan, endurgerð í RGB8 / RGBA8

## Afkastamælingar

${ ./bench.md }

Heimildarkóði fyrir mælingar og teikniskriftir má finna í [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
