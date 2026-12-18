# http/bench

HTTP 프로토콜 기본 구성 요소, 미들웨어 파이프라인 및 HTTP/1.1 파이프라이닝 서비스 마이크로 벤치마크 툴킷으로, 요청 헤더 파싱, 라우팅 분산 및 메모리 파이프라인 연결 처리 시간을 측정합니다.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) 및 [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)를 포함하며, 실제 루프백 TCP 비교는 [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp)를 참조하세요.

## 실행 방법

Native 또는 Wasm-GC 환경에서 메모리 수준 HTTP 마이크로 벤치마크를 실행합니다：

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

원클릭으로 Native, Wasm-GC 마이크로 벤치마크 및 루프백 TCP 대조 테스트를 실행합니다：

```bash
bun ./http/bench/script/run.js
```

## 평가 항목

- `headers_get_set_64`：`Headers`의 대소문자 비감응 조회, 설정 및 삭제 작업
- `cookie_get_multi_64`：`@base.cookie_get`을 사용하여 다중 키-값 `Cookie` 요청 헤더에서 지정된 필드 추출
- `router_mw_put_16`：`Router`가 `Cors`, `RealIp` 및 `TraceLog` 미들웨어 스택을 거치는 `PUT` 라우팅 분산
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn`이 메모리 파이프라인에서 처리하는 HTTP/1.1 파이프라이닝 `GET` 및 `PUT` 요청
