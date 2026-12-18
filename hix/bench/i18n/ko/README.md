# hix/bench

`hix` RPC 프레임워크 마이크로 벤치마크 및 엔드투엔드 스케줄링 성능 테스트 스위트. 라인 프로토콜 인코딩/디코딩, 쿠키 인코딩 및 서버 측 동시 요청 분산을 다루며, Rust 네이티브 `hix` 참조 구현과 비교합니다.

핵심 구성 요소는 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)에서 확인할 수 있습니다.

## 실행 방법

Native 또는 Wasm-GC 환경에서 release 벤치마크 실행:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Native, Wasm-GC 및 Rust 대조군 전체 벤치마크를 실행하고 요약 결과 출력:

```bash
bun ./hix/bench/script/run.js
```

## 평가 항목

- `frame_encode_16` / `frame_encode_into_16`: 배치 응답 프레임 독립 인코딩 및 버퍼 재사용 인코딩
- `frame_decode_16` / `frame_decode_view_16`: 배치 응답 프레임 전체 디코딩 및 제로 카피 뷰 순회
- `call_li_roundtrip_8`: `CallLi` 배치 요청 `icode` 인코딩/디코딩 및 파라미터 검증 왕복
- `b64url_roundtrip_64`: 장치 쿠키의 base64url 인코딩/디코딩 처리량
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: 단일 유니러리 호출, 동시 배치 호출 및 서버 측 스트리밍 푸시 엔드투엔드 스케줄링
- `cookie_i_existing`: `CookieI` 미들웨어 마운트 및 유효한 장치 쿠키 포함 전체 RPC 링크 소요 시간
