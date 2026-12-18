# color

Сурәтләрне кодлау һәм декодлау өчен BT.601 төс киңлеген үзгәртү һәм билинәр хроматиклыкны югарылату китапханәсе; арткы өлешкә карап ARMv8 NEON һәм x86_64 AVX2 / AVX-512 (Native эш вакытында тарату), Wasm SIMD128, шулай ук тармаксыз LUT эзләве (Wasm-GC / JS) аерым кузгатыла, һәр максат өчен чыгу битләре бертигез.

RGB8 / RGBA8 форматын макроблокларга туры килгән YUV420гә үзгәртү (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420нең тулы кадрын һәм юл саен билинәр хроматиклыкны югарылатып RGB8 / RGBA8гә торгызу (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), шулай ук сатурацияне чикләү һәм яктылыкны исәпләү коралларын үз эченә ала.

## Куллану мисалы

`moon.pkg` файлына кертегез:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 сурәтен YUV420 ясылыгына кодлагыз, аннары хроматиклыкны югарылатып RGBA8гә торгызыгыз:

```moonbit
// RGB8 керешен һәм Y/U/V чыгу ясылыкларын әзерләү
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8не үзгәртеп, YUV420 ясылыкларын тутыру
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Билинәр хроматиклыкны югарылатып RGBA8 пиксельләрен торгызу (Alpha 0xFF белән тутырыла)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Интерфейс аңлатмасы

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: бөтен саннарны `[0, 255]` аралыгына сатурацияләп чикләү, шулай ук бер пиксель өчен BT.601 studio-swing яктылыгын исәпләү
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: компакт яки адымлы RGB8 / RGBA8не макроблок читләре тутырылган Y/U/V ясылыкларына үзгәртү
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: тулы кадрдагы YUV420не билинәр хроматиклыкны югарылатып RGB8 / RGBA8гә үзгәртү
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: юл саен өске һәм аскы хроматик контекстны берләштереп, RGB8 / RGBA8не агымлы рәвештә югарылату һәм торгызу

## Җитештерүчәнлек бәяләве

${ ./bench.md }

Бәяләү чыганак коды һәм графиклар ясау скрипты [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) каталогында.
