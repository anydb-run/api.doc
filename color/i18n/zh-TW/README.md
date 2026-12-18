# color

面向影像編碼解碼的 BT.601 色彩空間轉換與雙線性色度上採樣函式庫，依後端分別啟用 ARMv8 NEON 與 x86_64 AVX2 / AVX-512（Native 執行期分發）、Wasm SIMD128 與零分支 LUT 查表（Wasm-GC / JS），各目標輸出位元一致。

包含 RGB8 / RGBA8 轉宏塊對齊 YUV420（`rgb_to_yuv420`、`rgba_to_yuv420`）、YUV420 滿幀與逐行雙線性色度上採樣還原 RGB8 / RGBA8（`yuv420_to_rgb`、`yuv420_to_rgba`、`yuv420_fancy_row_to_rgb`、`yuv420_fancy_row_to_rgba`），以及飽和截斷與亮度計算工具。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/color",
}
```

將 RGB8 影像編碼為 YUV420 平面，再上採樣還原為 RGBA8：

```moonbit
// 準備 RGB8 輸入與 Y/U/V 輸出平面
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 轉換並填充 YUV420 平面
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// 使用雙線性色度上採樣還原 RGBA8 像素（Alpha 填充為 0xFF）
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## 介面說明

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`：整數型飽和截斷至 `[0, 255]`，以及單像素 BT.601 studio-swing 亮度計算
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`：緊湊或帶步長 RGB8 / RGBA8 轉宏塊邊緣填充的 Y/U/V 平面
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：整幀 YUV420 雙線性色度上採樣轉 RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：按行結合上下色度上下文串流式上採樣還原 RGB8 / RGBA8

## 效能評測

${ ./bench.md }

評測原始碼與繪圖腳本見 [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)。
