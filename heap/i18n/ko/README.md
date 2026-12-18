# heap

순수 MoonBit으로 구현된 범용 이진 최소 힙 및 인덱싱 가능 최소 힙 라이브러리로, 외부 종속성이 없으며 Native, Wasm-GC, Wasm, JS 타겟을 모두 지원합니다.

`MinHeap`은 경량 우선순위 큐와 선형 시간 Floyd 힙 빌딩을 제공하며, `IndexedHeap`은 세대 및 에포크 검증을 포함한 `Handle`을 통해 임의의 요소에 대한 로그 시간 삭제 및 우선순위 업데이트를 지원합니다. 비동기 타이머 스케줄링 및 연결 유휴 상태 제거에 적합합니다.

## 사용 예시

`moon.pkg`에 다음과 같이 도입합니다.

```moonbit
import {
  "anydb/api/heap",
}
```

일반 최소 힙과 동적으로 삭제 및 수정이 가능한 인덱싱 최소 힙을 사용합니다.

```moonbit
// 선형 시간 인플레이스 힙 빌딩 후 최소 요소 제거
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// IndexedHeap을 사용하여 언제든지 취소하거나 우선순위를 조정할 수 있는 작업 핸들을 관리합니다.
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## 설계 및 특징

- 하향 및 상향 필터링 시 빈 자리를 이동시켜 매 교환 시 배열 쓰기 횟수를 줄입니다.
- `IndexedHeap`은 유휴 슬롯 스택을 통해 내부 메모리를 재사용하며, 요소를 제거할 때 즉시 참조를 비워 GC가 회수할 수 있도록 합니다.
- `Handle`은 슬롯 세대와 클리어 에포크를 함께 보유하여 이미 삭제되거나 비워진 핸들이 새로 작성된 항목을 잘못 조작하는 것을 방지합니다.

## 인터페이스 설명

### 범용 최소 힙

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: `Compare` 또는 사용자 정의 비교자에 따라 빈 힙을 생성합니다.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: 선형 시간으로 힙을 빌딩합니다.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: 힙에 요소 추가, 제거 및 단일 하향 필터링으로 최상단 요소를 교체하는 작업을 수행합니다.

### 인덱싱 가능 최소 힙

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: 인덱싱 가능 최소 힙을 생성합니다.
- `push(val)`: 요소를 삽입하고 위치 확인에 사용할 수 있는 불투명 `Handle`을 반환합니다.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: 최소 항목을 조회하거나 제거합니다.
- `remove(handle)` / `update(handle, val)`: 핸들을 통해 로그 시간 내에 노드를 삭제하거나 업데이트하고 힙 순서를 재정렬하며, 핸들이 무효화되면 `None`을 반환합니다.
- `length()` / `is_empty()` / `clear()`: 요소 수를 조회하거나 힙을 비워 초기화합니다(기존 핸들을 무효화).

소스 코드 및 테스트는 [heap](https://github.com/anydb-run/api/tree/main/heap)에서 확인할 수 있습니다.
