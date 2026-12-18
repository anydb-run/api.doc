# color

面向图像编解码的 BT.601 色彩空间转换与双线性色度上采样库，按后端分别启用 ARMv8 NEON 与 x86_64 AVX2 / AVX-512（Native 运行时分发）、Wasm SIMD128 与零分支 LUT 查表（Wasm-GC / JS），各目标输出比特一致。

包含 RGB8 / RGBA8 转宏块对齐 YUV420（`rgb_to_yuv420`、`rgba_to_yuv420`）、YUV420 满帧与逐行双线性色度上采样还原 RGB8 / RGBA8（`yuv420_to_rgb`、`yuv420_to_rgba`、`yuv420_fancy_row_to_rgb`、`yuv420_fancy_row_to_rgba`），以及饱和截断与亮度计算工具。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/color",
}
```

将 RGB8 图像编码为 YUV420 平面，再上采样还原为 RGBA8：

```moonbit
// 准备 RGB8 输入与 Y/U/V 输出平面
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 转换并填充 YUV420 平面
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// 使用双线性色度上采样还原 RGBA8 像素（Alpha 填充为 0xFF）
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## 接口说明

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`：整型饱和截断至 `[0, 255]`，以及单像素 BT.601 studio-swing 亮度计算
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`：紧致或带步长 RGB8 / RGBA8 转宏块边缘填充的 Y/U/V 平面
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：整帧 YUV420 双线性色度上采样转 RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：按行结合上下色度上下文流式上采样还原 RGB8 / RGBA8

## 性能评测

${ ./bench.md }

评测源码与绘图脚本见 [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)。
