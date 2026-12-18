# buf/bench

고성능 바이트 버퍼 및 제로 카피 스캔 벤치마크 스위트. [buf](https://github.com/anydb-run/api/tree/main/buf)의 `ByteBuf` 및 `ReadBuf`를 표준 라이브러리 `@buffer.Buffer`, `BytesView` 및 스칼라 파싱 구현과 비교합니다.

## 실행 방법

Native 또는 Wasm-GC 환경에서 release 벤치마크를 실행합니다:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

벤치마크 스크립트로 실행하여 비교 차트 또는 프로파일링 핫스팟을 출력합니다:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## 평가 항목

- `push_u32_le_4k` / `push_u64_le_4k`: 리틀엔디언 32비트 및 64비트 무부호 정수 대량 기록
- `push_bytes_64k` / `push_utf8_4k`: 대용량 바이트 슬라이스 추가 및 ASCII/UTF-8 문자열 인코딩 기록
- `frame_mux_4k`: 길이 패치(`patch_uint32_le`)가 포함된 다중 프레임 바이너리 패킷 멀티플렉싱 기록
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` 단일 바이트(`\n`) 및 줄바꿈 문자(`\r\n`) 고속 스캔
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64`로 ASCII 10진 정수 대량 파싱
