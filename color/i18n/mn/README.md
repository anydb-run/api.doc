# color

Зургийг кодчлох, тайлчлахад зориулсан BT.601 өнгөний огторгуйн хувиргалт болон билинейр хроматик дээшлэлтийн сан бөгөөд арын талд ARMv8 NEON болон x86_64 AVX2 / AVX-512-ыг тус тус идэвхжүүлсэн (Native ажиллах үед хуваарилна), Wasm SIMD128 болон салаагүй LUT хайлтын аргыг (Wasm-GC / JS) ашигласан, бүх байрлалд ижил битийн гаралт өгнө.

RGB8 / RGBA8-ыг макро блоктой нийцсэн YUV420 болгон хувиргах (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420-ын бүтэн кадр болон мөр мөрөөр билинейр хроматик дээшлэлт хийж RGB8 / RGBA8 болгон сэргээх (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), мөн ханах утгад хязгаарлах болон гэрэлтүүлэг тооцоолох хэрэгслүүдийг агуулна.

## Хэрэглээний жишээ

`moon.pkg`-д оруулна:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 зургийг YUV420 хавтгай болгон кодчилж, дараа нь дээшлүүлэн RGBA8 болгон сэргээнэ:

```moonbit
// RGB8 оролт болон Y/U/V гаралтын хавтгайг бэлтгэнэ
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8-ыг хувиргаж YUV420 хавтгайг дүүргэнэ
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Билинейр хроматик дээшлэлтээр RGBA8 пикселийг сэргээнэ (Alpha-г 0xFF-ээр дүүргэнэ)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Интерфейсийн тайлбар

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Бүхэл тоог `[0, 255]` хүрээнд ханах утгад хязгаарлах, мөн нэг пикселийн BT.601 studio-swing гэрэлтүүлгийг тооцоолох функцүүд
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Шингэн эсвэл алхмын зайтай RGB8 / RGBA8-ыг макро блокны ирмэгт дүүргэсэн Y/U/V хавтгай болгон хувиргана
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Бүтэн YUV420 кадрын хроматикийг билинейр дээшлүүлж RGB8 / RGBA8 болгон хувиргана
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Мөр мөрөөр дээд ба доод хроматикийн контекстыг нэгтгэн урсгал байдлаар дээшлүүлж RGB8 / RGBA8 болгон сэргээнэ

## Гүйцэтгэлийн үнэлгээ

${ ./bench.md }

Үнэлгээний эх код болон график зурах скриптүүд [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)-д байна.
