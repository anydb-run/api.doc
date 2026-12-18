# log

크로스 플랫폼 구조화 로그 라이브러리(`native`, `wasm`, `wasm-gc`, `js` 지원), 내부 패키지 종속성 없음, 모든 소요 시간은 밀리초(ms) 단위로 통일하고 소수점 첫째 자리까지 표시(`ms=0.3` 등), 모듈 스코프별 필터링 지원, 느린 요청/느린 쿼리에 대한 자동 경고 수준 상향 조정 지원, HTTP, `hix` RPC, PostgreSQL, Valkey와 원활하게 통합됨.

## 핵심 기능

- **크로스 플랫폼 안전 출력**：`native`/`js`는 기본적으로 표준 출력으로 전송되며, `wasm`/`wasm-gc`는 기본적으로 빈 구현으로 처리(`spectest` 임포트 추가 방지). Cloudflare Workers 환경에서는 [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf)가 호스트의 `console.debug`/`log`/`warn`/`error`를 자동으로 마운트함.
- **통일된 소요 시간 형식(ms, 소수점 첫째 자리까지 표시)**：`@exec.now_us()`와 `@log.us_to_ms(...)`를 사용하여 마이크로초 단위의 단조 증가 소요 시간을 수집하고, `@log.ms`와 `format_ms`를 통해 소수점 첫째 자리까지 표시된 밀리초 값(`ms=0.3`, `ms=12.0` 등)으로 통일하여 렌더링함.
- **두 가지 형식 지원**：사람이 읽기 쉬운 `Text`(`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`)와 한 줄 `Json`(`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`) 형식을 모두 지원함.
- **스코프 수준 및 느림 임계값**：전역 `Level`(`Debug` / `Info` / `Warn` / `Error` / `Off`), `set_scope_level`을 통한 영역별 제어, 그리고 `set_slow_ms` 또는 환경 변수(`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`) 설정을 지원함.
- **전체 링크 자동 포인트 기록**：
  - **HTTP**：`@mw.TraceLog::with_log()`가 `[http]` 요청 메서드(`GET`/`PUT`/`POST` 등), 경로, 쿼리 스트링, 상태 코드, `ok`, 클라이언트 IP 및 소요 시간 `ms`를 자동으로 기록함.
  - **`hix` RPC**：`@core.RpcConfig::default().with_log()`와 `hix/gen`을 결합하여 `[rpc]` 함수명, 호출 ID, 디코딩된 요청 파라미터(`#derive(Debug)`), 응답 상태 및 상태 코드, 비즈니스 오류, `ok` 및 소요 시간 `ms`를 자동으로 기록함.
  - **PostgreSQL**：`@pg`가 `[pg]` 노드, 데이터베이스 이름, SQL, 파라미터 목록, `ok`, 오류 및 소요 시간 `ms`를 자동으로 기록함.
  - **Valkey**：`@vk`가 `[vk]` 노드, 명령 또는 파이프라인 요약, 파라미터(`AUTH` 및 `HELLO ... AUTH` 비밀번호는 `"***"`로 자동 마스킹), `ok`, 오류 및 소요 시간 `ms`를 자동으로 기록함.

## 빠른 시작

```moonbit
// 코드 초기화(기본 수준은 Off로 설정하여 테스트 및 벤치마크에 영향이 없도록 함)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// 또는 환경 변수를 통해 초기화(예: LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
