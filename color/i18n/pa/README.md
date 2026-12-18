# color

ਇਮੇਜ ਕੋਡਿੰਗ-ਡੀਕੋਡਿੰਗ ਲਈ BT.601 ਕਲਰ-ਸਪੇਸ ਰੂਪਾਂਤਰਣ ਅਤੇ ਬਾਇਲੀਨੀਅਰ ਕ੍ਰੋਮੈਨਸੈਂਪਲਿੰਗ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ ਬੈਕਐਂਡ ਅਨੁਸਾਰ ARMv8 NEON ਅਤੇ x86_64 AVX2 / AVX-512 (Native ਰਨਟਾਈਮ ਵਿੱਚ ਵੰਡਿਆ), Wasm SIMD128 ਅਤੇ ਜ਼ੀਰੋ-ਬ੍ਰਾਂਚ LUT ਲੁੱਕਅੱਪ (Wasm-GC / JS) ਨੂੰ ਸਕ੍ਰਿਅਤ ਕਰਦੀ ਹੈ; ਹਰੇਕ ਟਾਰਗੇਟ ਦਾ ਆਉਟਪੁੱਟ ਬਿੱਟ-ਸਮਾਨ ਹੈ।

ਇਸ ਵਿੱਚ RGB8 / RGBA8 ਤੋਂ ਮੈਕ੍ਰੋਬਲਾਕ-ਅਲਾਈਨ YUV420 ਵਿੱਚ ਰੂਪਾਂਤਰਣ (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 ਦੇ ਪੂਰੇ ਫ੍ਰੇਮ ਅਤੇ ਹਰ ਲਾਈਨ ਉੱਤੇ ਬਾਇਲੀਨੀਅਰ ਕ੍ਰੋਮੈਨਸੈਂਪਲਿੰਗ ਰਾਹੀਂ RGB8 / RGBA8 ਨੂੰ ਮੁੜ-ਬਹਾਲ ਕਰਨਾ (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), ਅਤੇ ਸੈਚੁਰੇਸ਼ਨ ਕਲੈਂਪਿੰਗ ਤੇ ਚਮਕ ਗਣਨਾ ਟੂਲ ਸ਼ਾਮਲ ਹਨ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇੰਪੋਰਟ ਕਰੋ:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 ਇਮੇਜ ਨੂੰ YUV420 ਪਲੇਨ ਵਿੱਚ ਕੋਡ ਕਰੋ, ਫਿਰ ਅੱਪਸੈਂਪਲ ਕਰਕੇ RGBA8 ਵਿੱਚ ਮੁੜ-ਬਹਾਲ ਕਰੋ:

```moonbit
// RGB8 ਇਨਪੁੱਟ ਅਤੇ Y/U/V ਆਉਟਪੁੱਟ ਪਲੇਨ ਤਿਆਰ ਕਰੋ
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 ਨੂੰ ਰੂਪਾਂਤਰਿਤ ਕਰਕੇ YUV420 ਪਲੇਨ ਭਰੋ
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// ਬਾਇਲੀਨੀਅਰ ਕ੍ਰੋਮੈਨਸੈਂਪਲਿੰਗ ਨਾਲ RGBA8 ਪਿਕਸਲ ਮੁੜ-ਬਹਾਲ ਕਰੋ (Alpha ਨੂੰ 0xFF ਨਾਲ ਭਰੋ)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`：ਪੂਰਨਾਂਕ ਨੂੰ `[0, 255]` ਤੱਕ ਸੈਚੁਰੇਟ ਕਰਕੇ ਕਲੈਂਪ ਕਰਨਾ, ਅਤੇ ਇੱਕ ਪਿਕਸਲ ਲਈ BT.601 studio-swing ਚਮਕ ਦੀ ਗਣਨਾ
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`：ਕੰਪੈਕਟ ਜਾਂ ਸਟ੍ਰਾਈਡ-ਯੁਕਤ RGB8 / RGBA8 ਨੂੰ ਮੈਕ੍ਰੋਬਲਾਕ ਦੇ ਕਿਨਾਰਿਆਂ ਤੱਕ ਪੈਡ ਕੀਤੇ Y/U/V ਪਲੇਨ ਵਿੱਚ ਰੂਪਾਂਤਰਿਤ ਕਰਨਾ
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：ਪੂਰੇ ਫ੍ਰੇਮ ਦੇ YUV420 ਨੂੰ ਬਾਇਲੀਨੀਅਰ ਕ੍ਰੋਮੈਨਸੈਂਪਲਿੰਗ ਰਾਹੀਂ RGB8 / RGBA8 ਵਿੱਚ ਰੂਪਾਂਤਰਿਤ ਕਰਨਾ
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：ਹਰ ਲਾਈਨ ਉੱਤੇ ਉੱਪਰ-ਤਲੇ ਕ੍ਰੋਮੈਂਸੀ ਸੰਦਰਭਾਂ ਨੂੰ ਜੋੜ ਕੇ ਸਟ੍ਰੀਮਿੰਗ ਅੱਪਸੈਂਪਲਿੰਗ ਰਾਹੀਂ RGB8 / RGBA8 ਨੂੰ ਮੁੜ-ਬਹਾਲ ਕਰਨਾ

## ਪ੍ਰਦਰਸ਼ਨ ਮੁਲਾਂਕਣ

${ ./bench.md }

ਮੁਲਾਂਕਣ ਦਾ ਸੋਰਸ ਕੋਡ ਅਤੇ ਚਾਰਟ ਸਕ੍ਰਿਪਟ [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) ਵਿੱਚ ਹਨ।
