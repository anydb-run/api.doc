Apple M2 Max(ARM64 / ARMv8 NEON) 및 AMD Ryzen AI Max+ 395(x86_64 / AVX2 + AVX-512)를 기반으로, 표준·고화질 해상도에서 RGB8 / RGBA8과 YUV420 간 상호 변환 및 이중 선형 색도 상향 샘플링의 처리량을 `@color`와 C `libwebp`로 비교:

![MoonBit color와 C libwebp 처리량 비교](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- 순방향 변환(`rgb_to_yuv_512` 및 `rgba_to_yuv_1080p`): 다중 픽셀 그룹 벡터 로딩과 정수 고정 소수점 행렬 곱셈-덧셈을 채택하며, Native 백엔드는 NEON 및 AVX2 환경에서 색도 하향 샘플링을 병합
- 역방향 이중 선형 상향 샘플링(`yuv_to_rgb_512` 및 `yuv_to_rgba_1080p`): `libwebp`의 `WebPPictureYUVAToARGB` 참조 경로와 비교하며, BT.601 출력 비트 일관성을 유지
- Wasm-GC 타겟은 제로 분기 LUT 조회와 스캔라인 확장을 통해 픽셀별 곱셈·클리핑을 대체하여, 크로스 플랫폼 결정론과 실행 속도를 모두 고려
