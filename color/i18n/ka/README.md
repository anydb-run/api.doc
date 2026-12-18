# color

სურათების კოდირების/დეკოდირების მიზნით BT.601 საფეროვანი სივრცის გარდაქმნისა და ორწრფივი ქრომის გაზრდის ბიბლიოთეკა; ბეკენდის მიხედვით გააქტიურებულია ARMv8 NEON და x86_64 AVX2 / AVX-512 (Native-ის რეალურ დროში გადანაწილება), Wasm SIMD128 და ტოტალის გარეშე LUT ცხრილის მონახვა (Wasm-GC / JS); ყველა მიზნის გადანაშაუდი ბითობით იგივეა.

მოიცავს RGB8 / RGBA8-დან მაკრობლოკზე გათანაბრებულ YUV420-ზე გარდაქმნას (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 სრული კადრისა და ხაზზე-ხაზზე ორწრფივი ქრომის გაზრდის გარდაქმნას RGB8 / RGBA8-ად (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), ასევე დაჯდომის ტრუნკირებისა და სიკაშკაშის გამოთვლის ინსტრუმენტებს.

## გამოყენების მაგალითი

`moon.pkg`-ში შემოტანა:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 სურათის YUV420 სიბრტყედ კოდირება, შემდეგ გაზრდის გარდაქმნით RGBA8-ად დაბრუნება:

```moonbit
// RGB8 შესვლასა და Y/U/V გასვლის სიბრტყეების მომზადება
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 გარდაქმნა და YUV420 სიბრტყეების შევსება
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// ორწრფივი ქრომის გაზრდის გამოყენებით RGBA8 პიქსელების დაბრუნება (Alpha შევსებულია 0xFF-ით)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ინტერფეისის აღწერა

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`：მთელი რიცხვის დაჯდომის ტრუნკირება `[0, 255]` დიაპაზონში, ასევე ერთი პიქსელის BT.601 studio-swing სიკაშკაშის გამოთვლა
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`：კომპაქტური ან ნაბიჯის მქონე RGB8 / RGBA8-დან მაკრობლოკის წახნაგის შევსებით Y/U/V სიბრტყეებზე გარდაქმნა
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：სრული კადრის YUV420 ორწრფივი ქრომის გაზრდის გარდაქმნა RGB8 / RGBA8-ად
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：ხაზის მიხედვით ზედა და ქვედა ქრომის კონტექსტის გათვალისწინებით სტრიალოვანი გაზრდის გარდაქმნა RGB8 / RGBA8-ად

## შესრულების შემოწმება

${ ./bench.md }

შემოწმების საწყისი კოდისა და გრაფიკის სცრიპებისთვის იხილეთ [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
