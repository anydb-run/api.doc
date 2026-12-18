# color/bench

RGB/RGBA 및 YUV420 색 공간 변환 성능 벤치마크 툴킷으로, [color](https://github.com/anydb-run/api/tree/main/color)의 인코딩 및 디코딩 처리량을 측정하고 `libwebp` C 네이티브 참조 구현과 비교합니다.

## 실행 방법

Native 또는 Wasm-GC 환경에서 MoonBit 벤치마크 실행：

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C 참조 프로그램 컴파일 후 실행 및 MoonBit 비교 벤치마크 수행：

```bash
bun ./color/bench/script/run.js
```

비교 SVG 차트 미리보기 또는 생성 및 성능 프로파일링 실행：

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## 평가 항목

- `rgb_to_yuv_512`：중간 해상도(512×384) RGB24 → YUV420 플레인 인코딩
- `rgba_to_yuv_1080p`：풀 HD(1920×1080) RGBA32 → YUV420 플레인 인코딩
- `yuv_to_rgb_512`：중간 해상도(512×384) YUV420 → RGB24 복원
- `yuv_to_rgba_1080p`：풀 HD(1920×1080) YUV420 → RGBA32 복원
