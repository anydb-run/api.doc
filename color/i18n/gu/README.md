# color

ઇમેજ કોડિંગ-ડિકોડિંગ માટેનું BT.601 કલર-સ્પેસ રૂપાંતરણ અને બાઇલિનિયર ક્રોમિનેન્સ અપસેમ્પલિંગ લાઇબ્રેરી, જે બેકએન્ડ પ્રમાણે ARMv8 NEON અને x86_64 AVX2 / AVX-512 (Native રનટાઇમ પર વિતરણ), Wasm SIMD128 તથા શૂન્ય-શાખા LUT લુકઅપ (Wasm-GC / JS) સક્રિય કરે છે; દરેક લક્ષ્યનું આઉટપુટ બિટ-સંગત છે.

RGB8 / RGBA8 ને મેક્રોબ્લોક-અલાઇન્ડ YUV420 માં રૂપાંતરિત કરવાની (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 ના સંપૂર્ણ ફ્રેમ અને દરેક પંક્તિના બાઇલિનિયર ક્રોમિનેન્સ અપસેમ્પલિંગ દ્વારા RGB8 / RGBA8 પુનઃસ્થાપિત કરવાની (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`) તથા સેચ્યુરેશન ક્લેમ્પિંગ અને લ્યુમિનાન્સ ગણતરીનાં સાધનોનો સમાવેશ થાય છે.

## ઉપયોગનું ઉદાહરણ

`moon.pkg` માં આયાત કરો:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 ઇમેજને YUV420 પ્લેન તરીકે એન્કોડ કરો, પછી અપસેમ્પલ કરીને RGBA8 માં પુનઃસ્થાપિત કરો:

```moonbit
// RGB8 ઇનપુટ અને Y/U/V આઉટપુટ પ્લેન તૈયાર કરો
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 ને રૂપાંતરિત કરીને YUV420 પ્લેન ભરો
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// બાઇલિનિયર ક્રોમિનેન્સ અપસેમ્પલિંગ વાપરીને RGBA8 પિક્સેલ પુનઃસ્થાપિત કરો (Alpha ને 0xFF થી ભરો)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ઇન્ટરફેસ વિવરણી

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: પૂર્ણાંકને `[0, 255]` સુધી સેચ્યુરેટ કરીને ક્લેમ્પ કરે છે, તેમજ એક પિક્સેલનું BT.601 studio-swing લ્યુમિનાન્સ ગણે છે
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: સંકુચિત અથવા સ્ટ્રાઇડ-યુક્ત RGB8 / RGBA8 ને મેક્રોબ્લોકના કિનારાઓ સુધી પેડ કરેલા Y/U/V પ્લેનમાં રૂપાંતરિત કરે છે
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: સંપૂર્ણ YUV420 ફ્રેમનું બાઇલિનિયર ક્રોમિનેન્સ અપસેમ્પલિંગ કરીને RGB8 / RGBA8 માં રૂપાંતરિત કરે છે
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: દરેક પંક્તિ માટે ઉપર-નીચેના ક્રોમિનેન્સ સંદર્ભને સંયોજિત કરીને સ્ટ્રીમિંગ અપસેમ્પલિંગ દ્વારા RGB8 / RGBA8 પુનઃસ્થાપિત કરે છે

## પ્રદર્શન મૂલ્યાંકન

${ ./bench.md }

મૂલ્યાંકનનો સોર્સ કોડ અને ચાર્ટિંગ સ્ક્રિપ્ટ [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) માં જુઓ.
