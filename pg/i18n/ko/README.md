# pg

공유 파이프라인과 전송 계층을 기반으로 Native 및 Cloudflare Workers `cloudflare:sockets` Wasm-GC 타겟을 지원하는 순수 MoonBit 구현 비동기 PostgreSQL 클라이언트입니다.

SCRAM-SHA-256 / MD5 / 평문 인증, Direct TLS 및 StartTLS 업그레이드, 동시 파이프라인 요청, `with_tx` 전용 자동 롤백 트랜잭션, `@lru.Lru` 기반 고정 용량 미리 컴파일된 문장 캐시, 왕복 1회 캐시 미스 시 미리 컴파일 병합, `LISTEN` / `NOTIFY` 비동기 알림 채널, 제한된 연결 풀(`Pool`) 및 다중 페어 엔드 장애 조치와 연결 충동 방지(`PeerClient` 및 `ReadOnly`)를 지원합니다.

## 사용 예시

`moon.pkg`에 도입:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

연결 문자열을 통해 단일 PostgreSQL에 연결하고 동시 쿼리 및 트랜잭션을 실행:

```moonbit
// URI를 통해 구성을 생성하고 with_client를 이용해 자동 종료 관리
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // 동일 연결 내에서 동시 파이프라인 재사용 및 미리 컴파일 캐시 활용
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // 전용 트랜잭션: 함수에서 오류 발생 또는 비동기 취소 시 protect_from_cancel을 통해 ROLLBACK 전송
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

다중 페어 PostgreSQL 노드를 대상으로 고가용성 라우팅 및 읽기 전용 재시도 활성화:

```moonbit
// 쉼표로 구분된 다중 노드 연결 문자열 파싱 및 연결 충동 방지 지원
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only()는 Executor 인터페이스를 감싸며, 전송이 끊어질 경우 장애 조치 후 안전하게 재시도
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // 쓰기 쿼리 연결 끊김 후 조용히 재전송되지 않음
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## 성능 최적화 설계

- 공유 [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` 전이중 마이크로 배치 병합(`auto_pipeline` 기본 활성화, `auto_pipeline` 및 `auto_pipeline_limit`을 통해 조정 또는 비활성화 가능): 동일 연결의 동시 요청이 스케줄링된 마이크로 배치로 병합되어 전송되며, 응답은 Leader-Follower 읽기 코루틴에서 순서대로 복원됨
- 외부 쿼리 취소 및 관측 가능성: `Client`는 핸드셰이크 단계에서 `BackendKeyData`를 기록하며, `cancel_query()`를 통해 `CancelRequest`를 전송하여 서버의 느린 쿼리를 중단할 수 있습니다. `cancel_on_timeout`을 통한 타이머 취소 및 `on_query` 후크를 통한 SQL 실행 시간 기록을 지원합니다.
- `COPY` 스트리밍 가져오기/내보내기: 전용 채널을 통해 동기화하여 `copy_in` 대량 쓰기 및 `copy_out` 프레임별 콜백 출력을 지원하며, 제한된 연결 풀 `Pool`과 결합하여 동시 트랜잭션을 격리합니다.
- `@lru.Lru` 미리 컴파일 문장 캐시, 바이너리 결과 열 디코딩 및 왕복 1회 중복 제거: 동일한 구조의 SQL은 매개변수 OID에 따라 미리 컴파일된 핸들을 분할 캐싱합니다. 처음 캐시에 등록할 때 `@pg_proto.supports_binary_result`에 따라 `result_formats`를 미리 계산하며, 캐시 히트 실행 시 네이티브 바이너리 디코딩이 가능한 열에는 바이너리 결과 형식을 요청하고 사용자 정의 `type_map` 또는 날짜/시간 열에는 텍스트 형식을 유지합니다. 동시 콜드 스타트 시 동일한 SQL이 발생하면 `@rt.Waiter`를 통해 미리 컴파일 요청을 병합합니다. 캐시 제거 시 `Close(S)` 메시지를 새 문장의 왕복 1회 요청에 병합합니다.
- 트랜잭션 상태 보호: `with_tx` 외부에서 단독 `BEGIN`·`COMMIT`·`ROLLBACK` 전송을 방지합니다. `with_tx` 내부에서 예외 발생 또는 외부 `@rt.race` 취소 시 취소 불가능 영역에서 `ROLLBACK`을 전송합니다.

## 인터페이스 설명

### 구성 및 단일 클라이언트

- `Config::from_url(url)`: `postgres://` / `postgresql://` 연결 문자열을 파싱하며 `sslmode`(`prefer` / `allow`는 `tls_optional` 설정, 서버가 TLS를 거부할 경우 평문으로 회귀; `require` / `verify-*`는 TLS 요구), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` 및 `auto_pipeline`을 지원합니다. `Config`는 추가로 `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` 및 `dialer` 구성을 지원합니다.
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: 비동기 알림 구조체로 `pid`, `channel`, `payload`를 포함합니다.
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: 세마포어 기반 제한된 비동기 연결 풀로 `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()`를 지원하며 `Executor`를 구현합니다.
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` 구현체는 `query`와 `simple_query`만 제공하면 되며, `query_one`과 `exec`는 `query`를 기반으로 기본 구현을 제공합니다

### 고가용성 페어 클라이언트 및 오류 유형

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config`를 통해 단일 노드 구성 템플릿을 재사용하고, 페어 노드 집합 및 백오프·헤징 파라미터와 결합하여 [peer](https://github.com/anydb-run/api/tree/main/peer)에서 스케줄링합니다
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: 읽기 전용 라우팅을 위해 `Executor`를 구현하고 `query_scalar`를 제공하여, 저장소 로직이 페어 슬레이브 노드 또는 동일한 마스터 인스턴스로 전환할 수 있도록 합니다
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`를 제공하며, `is_transport()` 및 `message()` 메서드를 지원합니다

하위 프로토콜 인코딩/디코딩은 [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto)를 참조하세요.

## 로컬 컨테이너 테스트

디렉터리에는 듀얼 노드 PostgreSQL SCRAM-SHA-256 테스트 환경이 포함되어 있으며, 자세한 내용은 [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml)을 참조하세요. `ANYDB_LIVE_DOCKER=1`을 설정하고 `moon test --target native pg`를 실행하면 실제 데이터베이스의 엔드투엔드 통합 테스트를 수행할 수 있습니다.
