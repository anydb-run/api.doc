# color

பட encod/decod-களுக்கு BT.601 நிறமம் முறை மாற்றமும் இரட்டைவரிசை chroma upsampling நூலகமும்; backend-வாரி ARMv8 NEON, x86_64 AVX2 / AVX-512 (Native runtime dispatch), Wasm SIMD128, zero-branch LUT lookup (Wasm-GC / JS) செயல்படுத்தப்படுகிறது; ஒவ்வொரு target-லும் bit-identical output.

RGB8 / RGBA8-ஐ macro-block aligned YUV420-ஆக (`rgb_to_yuv420`, `rgba_to_yuv420`); YUV420 full-frame மற்றும் per-row இரட்டைவரிசை chroma upsampling மூலம் RGB8 / RGBA8-ஆக மீட்டெடுத்தல் (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`); saturation clipping மற்றும் luminance கணக்கீட்டு உதவிகளும் அடங்கும்.

## பயன்பாட்டு எடுத்துக்காட்டு

`moon.pkg`-இல் import செய்ய:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 படத்தை YUV420 தளங்களாக encode செய்து, பின் upsampling மூலம் RGBA8-ஆக மீட்டெடுக்க:

```moonbit
// RGB8 உள்ளீடு மற்றும் Y/U/V வெளியீட்டு தளங்களைத் தயார் செய்தல்
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8-ஐ YUV420 தளங்களுக்கு மாற்றி நிரப்புதல்
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// இரட்டைவரிசை chroma upsampling மூலம் RGBA8 பிக்சல்களை மீட்டெடுத்தல் (Alpha 0xFF ஆக நிரப்புதல்)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## இடைமுக விளக்கம்

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`：முழு எண் நிறைவு வெட்டுதல் மூலம் `[0, 255]` வரம்புக்குள் கொண்டுவருதல், மேலும் ஒற்றை-பிக்சல் BT.601 ஸ்டுடியோ-ஸ்விங் ஒளியளவுக் கணக்கீடு
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`：கோரப்பட்ட அல்லது படிவெளி கொண்ட RGB8 / RGBA8-ஐ மைக்ரோ-பிளாக் விளிம்பு நிரப்பல் Y/U/V தளங்களாக மாற்றுதல்
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：முழு-ஃபிரேம் YUV420 இருநேரியல் வண்ணத் தகைப்படுத்தல் மூலம் RGB8 / RGBA8-ஆக மாற்றுதல்
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：வரிவாரி மேல்-கீழ் வண்ணச் சூழல் தகவல்களை ஒருங்கிணைத்து ஸ்ட்ரீம் முறையில் RGB8 / RGBA8-ஐ மீட்டமைத்தல்

## செயல்திறன் மதிப்பீடு

${ ./bench.md }

மதிப்பீட்டு மூலக்குறிப்பு மற்றும் வரைபட உருவாக்கும் ஸ்கிரிப்டுகளை [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) இல் காண்க.
