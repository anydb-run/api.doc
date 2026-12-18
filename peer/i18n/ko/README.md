# peer

다중 피어 대상 범용 고가용성 연결 관리 라이브러리로, 로드 밸런싱 전략 선택, 지수 백오프 쿨다운 서킷브레이커, 싱글플라이트 재연결 병합, 인터리빙 헤지 연결 수립, 멱등성 안전 페일오버를 제공합니다.

다중 피어 PostgreSQL, Valkey 또는 무상태 서비스 노드를 운영하는 시나리오에 적용되며, 연결 관리와 읽기/쓰기 안전 전략을 분리합니다. 호출자가 작업의 멱등성을 명시적으로 표시(`retry=true`)하고 실패 원인이 전송 계층 단절인 경우에만 재연결 및 재시도를 수행하여 쓰기 명령의 무음 재실행을 방지합니다.

## 사용 예시

`moon.pkg`에서 도입:

```moonbit
import {
  "anydb/api/peer",
}
```

다중 피어 목록, 스무스 가중 라운드로빈 전략 및 인터리빙 헤지 지연을 설정:

```moonbit
// 피어 문자열 파싱 (포트가 명시적으로 지정되지 않은 경우 default_port 사용)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// 읽기 전용 또는 멱등 작업에만 retry=true를 활성화하여, 단절 후 다음 피어로 전환 재시도 허용
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## 알고리즘 및 성능

- 로드 밸런싱: `Order`는 동일 가중치 및 쿨다운 노드가 없을 때 빠른 경로로 정렬 스킵을 지원하고, `RoundRobin`은 스무스 가중 라운드로빈 및 단일 노드 상수 빠른 경로를 구현하여 우선 단계별로 고가중치 트래픽을 균일하게 분산하며, `Random`은 영이 아닌 가중치 누적 샘플링을 기반으로 합니다
- 지수 백오프 쿨다운: 연속 실패한 피어에 대해 2배씩 증가하는 쿨다운 시간으로 회피하며, 상한은 `max_cooldown_ms`로 제한되고 재연결 성공 시 쿨다운 카운트가 리셋됩니다
- 인터리빙 헤지 연결 수립: `hedge_ms`가 양수일 때, 주 다이얼이 헤지 임계치를 초과해도 연결이 수립되지 않으면 즉시 예비 노드를 조기에 시작하여 연결 경쟁을 수행합니다. 먼저 성공한 쪽이 연결을 인계하고 느린 브랜치를 취소합니다
- 동시 싱글플라이트 재연결: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight)를 재사용하여, 여러 고루틴이 동시에 단절 재연결을 트리거할 때 자동으로 동일한 연결 수립으로 병합됩니다

## 인터페이스 설명

### 노드 파싱 및 선택 전략

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`: 피어 노드 정의 및 일괄 파싱. IPv4, 도메인 및 `[IPv6]:port` 형식 지원
- `Balance`: `Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### 헤지 연결 수립 및 연결 매니저

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: 피어 세트 및 백오프, 헤지 설정
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` 선택 시퀀스대로 순차 또는 헤지 동시 다이얼을 발기
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`: `InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`, `message()` 메서드 제공

## 로컬 컨테이너 테스트

디렉터리 내 컨테이너 구성을 사용하여 노드 다운 및 실시간 스위치오버를 시뮬레이션할 수 있습니다. [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)을 참조하세요.
