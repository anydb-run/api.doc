# bench

서브패키지 간 공유하는 성능 마이크로벤치마크 헬퍼 라이브러리로, 적응형 중앙값 타이머, 결정적 테스트 데이터 빌더 및 JSON 지표 포맷터 도구를 제공하며 Native, Wasm, Wasm-GC 및 JS 타겟을 지원합니다.

## 사용 예시

`moon.pkg` 에 포함:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

적응형 중앙값 타이머로 동기 및 비동기 커널 소모 시간을 측정하고, 통일된 구조화된 지표를 출력합니다:

```moonbit
// 결정적 입력 슬라이스를 준비하고 적응형 마이크로벤치마크 타이밍을 실행
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// 바이트 스루풋 형식으로 JSON 지표를 출력
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## 인터페이스 설명

### 적응형 중앙값 타이밍

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: 단일 프리런 또는 시간 예산으로 반복 횟수를 보정하고 `(median_us, xor_sink)` 를 반환
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: 비동기 워크로드의 라운드별 중앙값 마이크로초 소모 시간을 측정

### 결정적 데이터 및 JSON 지표

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: 벤치마크 간 재현 가능한 의사난수 바이트 시퀀스를 생성
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: 표준 벤치마크 결과 JSON 객체를 구성

소스 코드 및 테스트는 [bench](https://atomgit.com/anydb/api/tree/main/bench) 를 참고하세요.
