# color

이미지 코덱용 BT.601 색 공간 변환 및 쌍선형 크로마 업샘플링 라이브러리. 백엔드별로 ARMv8 NEON 및 x86_64 AVX2 / AVX-512(Native 런타임 디스패치), Wasm SIMD128 및 무분기 LUT 룩업(Wasm-GC / JS)을 각각 활성화하며, 각 타깃의 출력 비트가 동일합니다.

RGB8 / RGBA8에서 매크로블록 정렬 YUV420 변환(`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 풀프레임 및 라인별 쌍선형 크로마 업샘플링으로 RGB8 / RGBA8 복원(`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), 포화 절단 및 밝기 계산 유틸리티를 포함합니다.

## 사용 예시

`moon.pkg`에 포함:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 이미지를 YUV420 평면으로 인코딩한 뒤, 업샘플링하여 RGBA8로 복원:

```moonbit
// RGB8 입력 및 Y/U/V 출력 평면 준비
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8를 변환하여 YUV420 평면에 채움
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// 쌍선형 크로마 업샘플링으로 RGBA8 픽셀 복원(Alpha는 0xFF로 채움)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## 인터페이스 설명

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: 정수 포화 절단을 `[0, 255]`로 제한하고, 단일 픽셀 BT.601 스터디오 스윙 밝기 계산
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: 밀집 또는 스테핑 RGB8 / RGBA8에서 매크로블록 패딩이 적용된 Y/U/V 평면으로 변환
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: 전체 프레임 YUV420 쌍선형 크로마 업샘플링으로 RGB8 / RGBA8 변환
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: 라인별 상하 크로마 컨텍스트를 결합한 스트리밍 업샘플링으로 RGB8 / RGBA8 복원

## 성능 벤치마크

${ ./bench.md }

벤치마크 소스 및 플롯 스크립트는 [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)에서 확인할 수 있습니다.
