Apple M2 Max(ARM64) 및 AMD Ryzen AI Max+ 395(x86_64) 기반, 기본 캔버스 크기로 `@captcha`(네이티브 C/SIMD 및 Wasm-GC)와 Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify)의 생성·렌더링·검증 처리량을 비교합니다:

![MoonBit captcha와 Rust captcha_verify 처리량 비교](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- 전체 생성 플로우에서 입자 렌더링과 동적 WebP 인코딩 소요 시간을 각각 측정하며, 네이티브 백엔드는 구조체 배열 입자 페이즈, NEON/AVX2 하늘광 렌더링, 분기 없는 광점 블렌딩을 활성화합니다
- 좌표 유도(`targets`) 및 클릭 검증(`verify`)은 BLAKE3와 WyRand 상태 계산에만 관여하며, 픽셀 버퍼의 인코딩 또는 디코딩이 필요하지 않습니다
- Wasm-GC와 네이티브는 동일한 구성, 솔트, 시드에서 좌표별로 일치하는 명중 위치를 생성합니다
