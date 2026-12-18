Apple M2 Max(ARM64 / macOS) 및 AMD Ryzen AI Max+ 395(x86_64 / Linux) 환경에서 Native 및 Wasm-GC 릴리스 타겟으로 `@buf.ByteBuf`, `@buf.ReadBuf`와 MoonBit 공식 표준 라이브러리 `@buffer.Buffer`(`moonbitlang/core/buffer`)의 읽기/쓰기 및 인캡슐레이션 처리량을 비교:

![MoonBit buf와 표준 라이브러리 buffer 처리량 비교](https://x-0.kdns.fr/tn2p0Ne2moRR-vk992AdJAIZx3fncxyhVI8Qd8h1qGM)

- `push_u32_le_4k` 및 `push_u64_le_4k`: 리틀 엔디안 정수를 연속 작성하여 단일 배열 확장 전략과 인라인 바이트 패킹의 쓰기 오버헤드를 검증
- `push_bytes_64k` 및 `frame_mux_4k`: 대용량 슬라이스 추가, 헤더 연결, 자리 표시자 및 제자리 복원 `patch_uint32_le`의 재사용 경로 커버
- `push_utf8_4k`: ASCII 고속 경로를 통해 인코딩 바이트를 일괄 복사하여 문자별 스캔과 반복 확장을 방지
- `find_byte_4k` 및 `find_crlf_4k`: `ReadBuf`가 SWAR 워드 내 바이트 마스크로 구분자를 병렬 탐색하여 바이트별 분기 판단을 감소
