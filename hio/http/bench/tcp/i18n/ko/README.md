# http/bench/tcp

HTTP/1.1 루프백 TCP 서버 처리량 비교 벤치마크. 동일한 로컬 루프백 동시 부하 테스트 환경에서 자체 개발한 [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)과 공식 `moonbitlang/core/async/http` 서버의 성능을 비교합니다.

메모리 수준 마이크로 벤치마크는 [http/bench](https://github.com/anydb-run/api/tree/main/http/bench)를 참조하세요.

## 실행 방법

이 벤치마크는 Native 타겟만 지원하며, 직접 실행하거나 통합 스크립트를 통해 처리량 비교 결과를 출력할 수 있습니다:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## 평가 항목

- `tcp_get_c1_300`: 단일 지속 연결로 `GET /health`를 연속 요청
- `tcp_get_c16_1600`: 다중 동시 지속 연결로 `GET /health` 요청
- `tcp_put128_c16_1600`: 다중 동시 지속 연결로 128바이트 페이로드를 전송하는 `PUT /echo` 에코 요청
