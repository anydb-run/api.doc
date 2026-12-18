# conn

PostgreSQL과 Valkey 간에 공유되는 하위 연결 엔진으로, 전이중 마이크로 배치 병합 Leader-Follower 파이프라인, 키별 단일 실행 연결 캐시 풀 및 제한된 세마포어 연결 풀을 제공합니다.

전이중 소켓 읽기/쓰기, 비동기 쓰기 병합, `@rt.pause()` 배치 플러시, Leader-Follower 응답 디코딩 및 분배, 동시성 취소 시 건너뛰기, 독점 트랜잭션 게이트를 단일 패키지에 통합하여 상위 프로토콜 클라이언트가 프레임 파싱 및 의미 계층에 집중할 수 있도록 합니다. 하위 슬라이딩 스트림 읽기 버퍼 `ReadBuf`는 [buf](https://github.com/anydb-run/api/tree/main/buf)에 위치합니다.

## 사용 예시

`moon.pkg`에 도입:

```moonbit
import {
  "anydb/api/conn",
}
```

전송 계층 및 프로토콜 인코딩/디코딩 어댑터를 기반으로 범용 전이중 파이프라인을 구축하고, 연결 풀에서 노드 주소별로 연결을 재사용:

```moonbit
// Codec을 통해 요청 및 응답 프레임 스트림 프로토콜을 어댑트
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// 전이중 동시성 실행, 내부적으로 인접한 요청 쓰기를 자동으로 마이크로 배치 병합
let reply = pipe.execute(wire_bytes, req)

// 주소별로 연결을 캐시, 동시성 최초 연결 시 자동으로 단일 실행 병합
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## 설계 및 성능

- 마이크로 배치 쓰기 병합: 쓰기 상호 배제 게이트 하에서 전송 대기 프레임을 먼저 캐시하고 `@rt.pause()`로 현재 마이크로 태스크 스케줄링 양을 양보하여, 동일한 라운드의 동시성 코루틴이 제출한 메시지를 단일 쓰기 작업으로 통합합니다. 상한은 `WRITE_COALESCE_LIMIT`에 의해 제한되며, 시스템 호출 및 엣지 런타임 상호작용 왕복을 줄입니다
- Leader-Follower 읽기 수렴: 동일한 시점에 단 하나의 리딩 코루틴만이 전송 스트림을 읽고, 대기열 맨 앞의 요청에 순차적으로 전달하거나 취소된 요청을 건너뜁니다. 완료 또는 종료 전 다음 대기자를 깨워, 리더 간 동시성 경합 및 파이프라인 위치 오류를 방지합니다
- 트랜잭션 독점 게이트: `with_exclusive`는 트랜잭션 또는 배치 작업이 수렴될 때까지 후속 일반 동시성 요청을 차단하여, 다른 코루틴의 쓰기가 트랜잭션 스트림에 혼입되는 것을 방지합니다

## 인터페이스 설명

### 프로토콜 어댑터 및 전이중 파이프라인

- `Codec[Req, Resp]` 및 `StepResult[Resp]`: `feed`, `step`, `on_fatal`을 통해 분할된 바이너리 입력과 요청 완료 판정을 분리합니다. `StepResult`는 `NeedMore`, `Done(Resp)`, `Failed(Error)`를 포함합니다
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: 전이중 연결 파이프라인을 생성합니다
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: 바이트 슬라이스를 제출하거나 공유 `@buf.ByteBuf`에 직접 쓰고 응답을 기다립니다
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: 독점 트랜잭션 게이트, 단일 단계 펌핑 및 프레임 푸시, 쓰기 대기열 유휴 상태 대기
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: 파이프라인 상태 조회 및 장애 수렴

### 연결 풀 및 오류 분류

- `Pool(is_closed~, close_conn~, closed_error~)`: 키별 단일 실행 재사용 연결 풀로, `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`를 제공합니다
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: 세마포어 기반의 제한된 대여/반납 연결 풀로, 반납 시 건강성 검사 및 `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`를 지원합니다
- `classify_error(err)` 및 `ErrKind`(`Closed`, `Timeout`, `Transport(String)`, `Other`): 하위 오류를 통일된 오류 범주로 분류합니다

소스 코드 및 테스트는 [conn](https://github.com/anydb-run/api/tree/main/conn)을 참조하십시오.
