# lb

순수 MoonBit로 구현된 로드 밸런싱 및 지수 백오프 알고리즘 라이브러리로, 외부 종속성이 전혀 없으며 Native, Wasm-GC, Wasm, JS 타깃을 동시에 지원합니다.

평활 가중 라운드로빈, 동일 확률 및 가중치 기반 랜덤 셔플, 지터가 적용된 절단 지수 백오프 알고리즘을 분리하여 시스템 클럭이나 난수 소스에 종속되지 않도록 했으며, 결정론적 단위 테스트와 크로스 플랫폼 재사용이 용이합니다.

## 사용 예시

`moon.pkg`에 도입:

```moonbit
import {
  "anydb/api/lb",
}
```

지수 백오프와 평활 가중 라운드로빈 스케줄러 구성:

```moonbit
// attempt번째 재연결 지연을 계산하며 상한값으로 절단하고 지터 전략을 적용
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// 가중치에 따라 평활 가중 라운드로빈 스케줄러 생성
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// 후보 노드 슬라이스의 페일오버 순서를 제자리에서 계산
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## 알고리즘 및 특징

- `Swrr`은 모든 노드의 가중치가 동일할 때 상수 시간 커서 라운드로빈 패스를 사용하며, 가중치가 다른 경우에도 평활한 분포를 유지해 가중치가 높은 노드가 연속적으로 폭주하는 것을 방지합니다
- `Swrr::order_subset`, `uniform_shuffle`, `weighted_shuffle`은 모두 인덱스 구간을 기반으로 제자리 재배열을 지원하며 추가 슬라이스 할당이 발생하지 않습니다
- `Backoff::delay_ms`는 비트 연산으로 상한값을 절단하고 `Int64` 산술로 시프트 오버플로우를 방지하며 `None`, `Full`, `Equal` 지터를 지원합니다

## 인터페이스 설명

### 절단 지수 백오프

- `Jitter`: 지터 모드 열거형(`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: 구성을 생성하고 백오프 밀리초를 계산

### 평활 가중 라운드로빈 및 셔플

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: 스케줄러 상태 생성 및 초기화
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: 다음 노드 선택 또는 후보 슬라이스에 우선순위 순서 배정
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: 복원 없는 동일 가중치 셔플 및 가중치 셔플

### 오류 유형

- `LbError`: `InvalidBackoff`와 `InvalidWeights`를 포함하며 `message()` 메서드를 제공합니다

소스 코드 및 테스트는 [lb](https://github.com/anydb-run/api/tree/main/lb)에서 확인하세요.
