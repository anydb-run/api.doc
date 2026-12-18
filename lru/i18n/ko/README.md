# lru

순수 MoonBit로 구현된 고성능 범용 LRU 캐시 라이브러리로, Native와 Wasm-GC 타깃을 모두 지원합니다.

정적 인덱스 배열에 이중 연결 리스트 인덱스와 유휴 슬롯 회수 연결 리스트를 결합한 설계로, 예열 후 읽기·쓰기와 항목 제거가 모두 상각 상수 시간 내에 완료되며 노드 객체의 빈번한 할당이 없습니다. 항목이 제거되거나 삭제되거나 용량이 축소될 때 키-값 참조를 자동으로 비워 GC가 즉시 회수할 수 있게 합니다.

## 사용 예시

`moon.pkg`에 추가합니다:

```moonbit
import {
  "anydb/api/lru",
}
```

고정 용량 캐시를 생성하고, 조회 히트 시 승격 및 명시적으로 제거 슬롯을 미리 예약합니다:

```moonbit
// 용량 상한이 있는 캐시를 생성하고 키-값 쌍을 기록합니다
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// 조회가 히트하면 해당 항목을 최근 사용 쪽으로 이동시키며, peek은 원래 순서를 유지합니다
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// 새 항목을 기록하기 전에 가장 오래 사용되지 않은 항목을 미리 제거하여 외부 정리 비용을 합칠 수 있습니다
let pre_evict = cache.evict_if_full()
```

## 설계 및 성능

- 하위 계층에서는 정수 인덱스로 힙 포인터를 대체하여 이중 연결 리스트를 유지하므로 GC 스캔 부담을 줄이고 캐시 지역성을 높입니다
- 유휴 슬롯 연결 리스트와 `Map[K, Int]` 인덱스를 함께 사용하여 `get`, `put`, `remove` 모두 상수 시간 복잡도를 가집니다
- `evict_if_full()`과 `pop_lru()`를 제공하여 상위 계층(예: PostgreSQL 준비된 문장 캐시)이 제거가 발생할 때 닫기 문장 메시지를 같은 네트워크 왕복에 함께 보낼 수 있게 합니다
- 런타임에 용량을 동적으로 조정(`resize`)하는 것과 용량 0 비활성화 모드를 지원합니다

## 인터페이스 설명

### 생성 및 용량 조회

- `Lru(capacity)`: 최대 항목 수로 캐시를 생성하며, 양수가 아닌 용량은 캐시 동작을 자동으로 비활성화합니다
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: 용량을 조회하거나 동적으로 축소하며, 상한을 초과하면 LRU 순서대로 제거된 항목 목록을 반환합니다

### 읽기/쓰기 및 제거 작업

- `get(key)` / `peek(key)` / `contains(key)`: 항목을 조회합니다. `get`만 최근 사용 순서를 갱신합니다
- `peek_mru()` / `peek_lru()`: 순서를 바꾸지 않고 맨 앞과 맨 뒤 항목을 확인합니다
- `iter()`: 최근 사용 순에서 가장 오래 사용되지 않은 순으로 키-값 쌍을 순회합니다
- `put(key, val)` / `get_or_insert(key, init)`: 기록하거나 지연 초기화하며, 용량이 가득 차면 제거된 기존 키-값 쌍을 반환합니다
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: 정밀 제거, 단일 항목 삭제 또는 내부 저장소 초기화

소스 코드와 테스트는 [lru](https://atomgit.com/anydb/api/tree/main/lru)에서 볼 수 있습니다.
