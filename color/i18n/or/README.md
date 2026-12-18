# color

ଚିତ୍ର ଏନକୋଡିଂ ଓ ଡିକୋଡିଂ ପାଇଁ BT.601 ରଙ୍ଗ-ସ୍ଥାନ ରୂପାନ୍ତର ଓ ଦ୍ୱିରୈଖିକ କ୍ରୋମା ଅପସ୍ୟାମ୍ପଲିଂ ଲାଇବ୍ରେରୀ, ବ୍ୟାକେଣ୍ଡ ଅନୁଯାୟୀ ARMv8 NEON ଓ x86_64 AVX2 / AVX-512 (Native ରନଟାଇମ ବଣ୍ଟନ), Wasm SIMD128 ଓ ଶୂନ-ବ୍ରାଞ୍ଚ LUT ଟେବୁଲ ଲୁକଅପ (Wasm-GC / JS) ସକ୍ରିୟ କରାଯାଏ, ପ୍ରତ୍ୟେକ ଲକ୍ଷ୍ୟର ଆଉଟପୁଟ ବିଟ ସମାନ ରହେ।

RGB8 / RGBA8 କୁ ମାକ୍ରୋବ୍ଲକ-ସଜ୍ଜିତ YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 ପୂର୍ଣ୍ଣ-ଫ୍ରେମ ଓ ଧାଡ଼ି-ଅନୁଯାୟୀ ଦ୍ୱିରୈଖିକ କ୍ରୋମା ଅପସ୍ୟାମ୍ପଲିଂ ଦ୍ୱାରା RGB8 / RGBA8 ପୁନରୁଦ୍ଧାର (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), ତଥା ସ୍ୟାଚୁରେସନ କ୍ଲାମ୍ପ ଓ ଉଜ୍ଜ୍ୱଳତା ଗଣନା ଉପକରଣ ଅନ୍ତର୍ଭୁକ୍ତ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଆମଦାନି କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 ଚିତ୍ରକୁ YUV420 ପ୍ଲେନରେ ଏନକୋଡ କରି, ପୁନଃ ଅପସ୍ୟାମ୍ପଲିଂ ଦ୍ୱାରା RGBA8 ରେ ପୁନରୁଦ୍ଧାର କରନ୍ତୁ:

```moonbit
// RGB8 ଇନପୁଟ ଓ Y/U/V ଆଉଟପୁଟ ପ୍ଲେନ ପ୍ରସ୍ତୁତ କରନ୍ତୁ
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 ରୂପାନ୍ତର କରି YUV420 ପ୍ଲେନ ପୂରଣ କରନ୍ତୁ
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// ଦ୍ୱିରୈଖିକ କ୍ରୋମା ଅପସ୍ୟାମ୍ପଲିଂ ବ୍ୟବହାର କରି RGBA8 ପିକ୍ସେଲ ପୁନରୁଦ୍ଧାର କରନ୍ତୁ (Alpha କୁ 0xFF ରେ ପୂରଣ କରାଯାଏ)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ଇଣ୍ଟରଫେସ ବିବରଣୀ

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: ପୂର୍ଣ୍ଣାଙ୍କକୁ ସ୍ୟାଚୁରେସନ ସହ `[0, 255]` ପର୍ଯ୍ୟନ୍ତ କ୍ଲାମ୍ପ କରେ, ଏବଂ ଗୋଟିଏ ପିକ୍ସେଲର BT.601 studio-swing ଉଜ୍ଜ୍ୱଳତା ଗଣନା କରେ
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: ସଂକୁଚିତ କିମ୍ବା ଷ୍ଟ୍ରାଇଡ-ଯୁକ୍ତ RGB8 / RGBA8 କୁ ମାକ୍ରୋବ୍ଲକ କିନାରା ପୂରଣ ସହ Y/U/V ପ୍ଲେନକୁ ରୂପାନ୍ତର କରେ
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: ସମ୍ପୂର୍ଣ୍ଣ ଫ୍ରେମ YUV420 ରୁ ଦ୍ୱିରୈଖିକ କ୍ରୋମା ଅପସ୍ୟାମ୍ପଲିଂ ଦ୍ୱାରା RGB8 / RGBA8 କୁ ରୂପାନ୍ତର କରେ
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: ଧାଡ଼ି ଅନୁଯାୟୀ ଉପର ଓ ତଳ କ୍ରୋମା ପ୍ରସଙ୍ଗକୁ ମିଶାଇ ଷ୍ଟ୍ରିମିଂ ଅପସ୍ୟାମ୍ପଲିଂ ଦ୍ୱାରା RGB8 / RGBA8 ପୁନରୁଦ୍ଧାର କରେ

## କାର୍ଯ୍ୟଦକ୍ଷତା ମୂଲ୍ୟାଙ୍କନ

${ ./bench.md }

ମୂଲ୍ୟାଙ୍କନ ସ୍ରୋତ କୋଡ ଓ ଚିତ୍ରାଙ୍କନ ସ୍କ୍ରିପ୍ଟ [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) ରେ ଦେଖନ୍ତୁ।
