# webp

WebP 静态图与动态图编解码库，同时支持 Native、Wasm、Wasm-GC 与 JS 目标。

支持 VP8 有损、VP8L 无损、VP8X + ALPH 带透明通道有损以及 VP8X + ANIM + ANMF 动态图封装，并通过系统 `libwebp` 双向解码互通校验。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/webp",
}
```

静态图编码与解码：

```moonbit
// 有损编码与无损编码
let lossy = @webp.encode_rgb(rgb_bytes, width, height)
let lossless = @webp.encode_rgba(
  rgba_bytes,
  width,
  height,
  config=@webp.EncodeConfig::lossless(effort=1),
)

// 解码静态图或动画首帧，并指定目标像素布局
let img = @webp.decode(lossy, layout=Rgb8)
let rgba_img = @webp.decode_rgba(lossless)
let _ = (img, rgba_img)
```

动画编码与按帧合成解码：

```moonbit
// 创建动态图编码器并启用最小差异区域裁剪
let enc = @webp.AnimEncoder(
  width,
  height,
  loop_count=0,
  minimize_size=true,
  config=@webp.EncodeConfig::lossy(quality=80, effort=1),
)
enc.add_frame(frame0_rgba, Rgba8, 80)
enc.add_frame(frame1_rgba, Rgba8, 80)
let webp_bytes = enc.finalize()

// 按画布尺寸逐帧合成解码并支持重置回放
let dec = @webp.AnimDecoder(webp_bytes, layout=Rgba8)
while dec.next_frame() is Some(frame) {
  let _ = (frame.duration_ms, frame.pixels)
}
dec.reset()
```

## 接口说明

### 像素布局与编码配置

- `PixelLayout`：目标像素排布枚举，含 `Rgb8` 与 `Rgba8`
- `EncodeConfig::default()` / `EncodeConfig::lossy(quality?, effort?)` / `EncodeConfig::lossless(effort?)`：创建默认、有损或无损编码配置
- `DecodedImage`：静态图或单帧解码结果，包含 `width`、`height`、`has_alpha` 与 `pixels`
- `WebpError`：错误类型，包括 `InvalidHeader`、`InvalidBitstream`、`InvalidDimensions`、`UnsupportedFeature`、`InvalidConfig`、`TruncatedInput`，提供 `message()` 方法

### 静态图编解码

- `encode_rgb(pixels, width, height, config?)` / `encode_rgb_fixedarray(pixels, width, height, config?)`：将紧密排列的 `RGB8` 数据编码为 WebP
- `encode_rgba(pixels, width, height, config?)` / `encode_rgba_fixedarray(pixels, width, height, config?)`：将 `RGBA8` 数据编码为无损 VP8L 或带 `ALPH` 的有损 VP8X
- `decode(data, layout?)` / `decode_rgb(data)` / `decode_rgba(data)`：识别容器并解码静态图或动画首帧

### 容器解复用与动画编解码

- `Demuxer(data)`：解析 RIFF 容器头、帧数、循环次数与画布尺寸，提供 `frame_count()`、`frame_info(index)`（返回 `AnimFrameInfo`）及单帧裸像素解码 `decode_frame_pixels(index, layout)`
- `AnimEncoder(width, height, loop_count?, bg_color?, minimize_size?, config?)`：增量写入动画帧（`add_frame` / `add_frame_fixedarray`）并输出容器（`finalize`）
- `Vp8AnimEncoder(width, height, quality?, effort?, loop_count?, bg_color?)`：面向全画布不透明 RGB8 帧的轻量 VP8 动画编码器，提供 `add_frame_rgb_fixedarray(pixels, duration_ms)` 与 `finalize()`
- `AnimDecoder(data, layout?)`：按 WebP 动画混合与背景擦除语义逐帧输出 `DecodedFrame`，提供 `next_frame()`、`reset()`、`width()`、`height()`、`frame_count()` 与 `loop_count()`

## 实现机制

- Native 后端通过 C 桩代码启用 ARM64 NEON 与运行时检测的 x86_64 AVX2 / SSE4.1 SIMD，融合宏块编码、解码、环路滤波、VP8L 预测变换、令牌写出、多组解码及动画差异区域计算
- Wasm 后端启用 SIMD128 `v128` 向量路径；Wasm-GC 与 JS 后端采用标量与 SWAR 路径
- VP8 熵编码采用 64 位寄存器累加器、SWAR 进位批量冲刷与 `clz` 归一化，低耗档位帧间直接单遍写出系数并复用前帧概率表
- VP8L 编解码结合分块预测变换、调色板颜色索引、2D 对角距匹配与根表 Huffman 快速解码

## 性能评测

${ ./bench.md }

基准程序与 `libwebp` 对比脚本见 [webp/bench](https://github.com/anydb-run/api/tree/main/webp/bench)。
