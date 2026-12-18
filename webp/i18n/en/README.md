# webp

A WebP static and animated image codec library supporting Native, Wasm, Wasm-GC, and JS targets.

Supports VP8 lossy, VP8L lossless, VP8X + ALPH lossy with transparency, and VP8X + ANIM + ANMF animated image packaging, with bidirectional decode interoperability verified against the system `libwebp`.

## Usage Examples

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/webp",
}
```

Static image encoding and decoding:

```moonbit
// Lossy encoding and lossless encoding
let lossy = @webp.encode_rgb(rgb_bytes, width, height)
let lossless = @webp.encode_rgba(
  rgba_bytes,
  width,
  height,
  config=@webp.EncodeConfig::lossless(effort=1),
)

// Decode a static image or the first frame of an animation, specifying the target pixel layout
let img = @webp.decode(lossy, layout=Rgb8)
let rgba_img = @webp.decode_rgba(lossless)
let _ = (img, rgba_img)
```

Animated image encoding and per-frame composited decoding:

```moonbit
// Create an animated image encoder and enable minimal-difference region cropping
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

// Composite and decode frames one by one at canvas size, with playback reset supported
let dec = @webp.AnimDecoder(webp_bytes, layout=Rgba8)
while dec.next_frame() is Some(frame) {
  let _ = (frame.duration_ms, frame.pixels)
}
dec.reset()
```

## API Reference

### Pixel Layout and Encoding Configuration

- `PixelLayout`: enumeration of target pixel arrangements, including `Rgb8` and `Rgba8`
- `EncodeConfig::default()` / `EncodeConfig::lossy(quality?, effort?)` / `EncodeConfig::lossless(effort?)`: Create default, lossy, or lossless encoding configurations
- `DecodedImage`: decoding result for a static image or a single frame, containing `width`, `height`, `has_alpha`, and `pixels`
- `WebpError`: Error type, including `InvalidHeader`, `InvalidBitstream`, `InvalidDimensions`, `UnsupportedFeature`, `InvalidConfig`, and `TruncatedInput`, providing a `message()` method

### Static Image Encoding and Decoding

- `encode_rgb(pixels, width, height, config?)` / `encode_rgb_fixedarray(pixels, width, height, config?)`：Encodes tightly packed `RGB8` data as WebP
- `encode_rgba(pixels, width, height, config?)` / `encode_rgba_fixedarray(pixels, width, height, config?)`：Encodes `RGBA8` data as lossless VP8L or lossy VP8X with `ALPH`
- `decode(data, layout?)` / `decode_rgb(data)` / `decode_rgba(data)`: Identify the container and decode a static image or the first frame of an animation

### Container Demuxing and Animation Encoding/Decoding

- `Demuxer(data)`: Parse the RIFF container header, frame count, loop count, and canvas size; provides `frame_count()`, `frame_info(index)` (returning `AnimFrameInfo`), and single-frame raw pixel decoding via `decode_frame_pixels(index, layout)`
- `AnimEncoder(width, height, loop_count?, bg_color?, minimize_size?, config?)`：Incrementally writes animation frames (`add_frame` / `add_frame_fixedarray`) and outputs the container (`finalize`)
- `Vp8AnimEncoder(width, height, quality?, effort?, loop_count?, bg_color?)`: A lightweight VP8 animation encoder for fully opaque full-canvas RGB8 frames, providing `add_frame_rgb_fixedarray(pixels, duration_ms)` and `finalize()`
- `AnimDecoder(data, layout?)`: Output `DecodedFrame` objects frame by frame following WebP animation blending and background-erasing semantics, providing `next_frame()`, `reset()`, `width()`, `height()`, `frame_count()`, and `loop_count()`

## Implementation Mechanism

- The Native backend enables ARM64 NEON and runtime-detected x86_64 AVX2 / SSE4.1 SIMD via C stubs, fusing macroblock encoding, decoding, loop filtering, VP8L prediction transforms, token output, multi-group decoding, and animation difference-region computation
- The Wasm backend enables the SIMD128 `v128` vector path; the Wasm-GC and JS backends use scalar and SWAR paths
- VP8 entropy coding uses a 64-bit register accumulator, SWAR carry-batch flushing, and `clz` normalization; at low-effort levels, coefficients are written directly in a single pass between frames and the previous frame's probability table is reused
- VP8L encoding and decoding combine block-based predictive transforms, palette color indexing, 2D diagonal-distance matching, and fast root-table Huffman decoding

## Performance Evaluation

${ ./bench.md }

Benchmark programs and `libwebp` comparison scripts are in [webp/bench](https://github.com/anydb-run/api/tree/main/webp/bench).
