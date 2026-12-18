# color

ပုံရိပ် encode/decode အတွက် BT.601 အရောင်ကွင်း အသွင်ပြောင်းခြင်းနှင့် bilinear chroma upsampling library တစ်ခုဖြစ်ပြီး၊ backend အသီးသီးအတွက် ARMv8 NEON နှင့် x86_64 AVX2 / AVX-512 (Native runtime dispatch)၊ Wasm SIMD128 နှင့် branch-less LUT lookup (Wasm-GC / JS) တို့ကို သီးခြားစီ ဖွင့်ထားကာ target အသီးသီး၏ output bit-level တူညီသည်။

RGB8 / RGBA8 ကို macro-block aligned YUV420 သို့ အသွင်ပြောင်းခြင်း (`rgb_to_yuv420`၊ `rgba_to_yuv420`)၊ YUV420 full-frame နှင့် row-by-row bilinear chroma upsampling ဖြင့် RGB8 / RGBA8 ပြန်ဖန်တီးခြင်း (`yuv420_to_rgb`၊ `yuv420_to_rgba`၊ `yuv420_fancy_row_to_rgb`၊ `yuv420_fancy_row_to_rgba`)၊ ထို့ပြင် saturation clamp နှင့် luma တွက်ချက်မှု utility များ ပါဝင်သည်။

## အသုံးပြုပုံနမူနာ

`moon.pkg` တွင် import လုပ်ပါ-

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 ပုံရိပ်ကို YUV420 plane အဖြစ် encode ပြီးနောက် upsampling ဖြင့် RGBA8 အဖြစ် ပြန်ဖန်တီးပါ-

```moonbit
// RGB8 input နှင့် Y/U/V output plane များကို ပြင်ဆင်ပါ
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 ကို အသွင်ပြောင်းကာ YUV420 plane များကို ဖြည့်ပါ
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// bilinear chroma upsampling ဖြင့် RGBA8 pixel များကို ပြန်ဖန်တီးပါ (Alpha ကို 0xFF ဖြင့် ဖြည့်ထားသည်)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## API ရှင်းလင်းချက်

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`- integer ကို `[0, 255]` တွင်း၌ saturation clamp ပြုလုပ်ခြင်းနှင့် pixel တစ်ခုအတွက် BT.601 studio-swing luma တွက်ချက်ခြင်း
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`- compact သို့မဟုတ် stride ပါရှိသော RGB8 / RGBA8 ကို macro-block edge-padded Y/U/V plane များအဖြစ် အသွင်ပြောင်းခြင်း
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`- full-frame YUV420 ကို bilinear chroma upsampling ဖြင့် RGB8 / RGBA8 အဖြစ် အသွင်ပြောင်းခြင်း
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`- row-by-row အနေဖြင့် အပေါ်/အောက် chroma context များကို ပေါင်းစပ်ကာ streaming upsampling ဖြင့် RGB8 / RGBA8 ပြန်ဖန်တီးခြင်း

## Performance benchmark

${ ./bench.md }

Benchmark source code နှင့် ပုံဆွဲ script များကို [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) တွင် ကြည့်ပါ။
