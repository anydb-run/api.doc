# captcha

유광 입자 클릭형 인증코드 생성 및 검증 라이브러리로, Native, Wasm, Wasm-GC 및 JS 타겟을 동시에 지원합니다.

챌린지 이미지를 동적 WebP 애니메이션으로 렌더링하며, 내부적으로 [webp](https://github.com/anydb-run/api/tree/main/webp)에 의존해 손실 애니메이션 인코딩을 수행하고, [blake3](https://github.com/anydb-run/api/tree/main/blake3) 결정론적 키 파생과 WyRand 의사난수 스트림을 통해 무상태 히트 영역이 Rust 구현의 좌표별 결과와 일치하도록 보장합니다.

## 사용 예시

`moon.pkg`에 도입합니다:

```moonbit
import {
  "anydb/api/captcha",
}
```

인증코드를 생성하고, 상호작용 안내를 렌더링하며, 사용자 클릭을 비동기적으로 영구 저장하고 검증합니다:

```moonbit
// I/O 없는 순수 함수 방식(호스트가 비동기 저장을 직접 제어하는 시나리오에 적합)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// 호스트가 비동기적으로 저장소에 기록하고 검증 시 seed를 원자적으로 삭제한 후 클릭 좌표를 대조합니다
@captcha.verify_clicks(cfg, salt, seed, clicks)

// 비동기 Store 방식(코루틴 중단/복구 및 백엔드 저장소 연동 지원)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// 챌린지를 생성하고 비동기적으로 store에 기록합니다(ttl_s~ 초 단위 만료 시간 포함)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips는 순서가 있는 SVG 안내 그래픽이고, ch.rounds[0].webp는 동적 WebP 바이트 스트림입니다

// 검증 시 원자적 del(seed) 소비가 트리거되며, 검증 후 시드가 무효화됩니다
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

독립 함수로 히트 영역을 추론하거나 단일 라운드 챌린지를 생성합니다:

```moonbit
// 검증 지점만 추론하고 이미지 렌더링은 실행하지 않습니다
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// 지정된 라운드의 상호작용 그래픽과 동적 WebP를 독립적으로 렌더링합니다
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## 인터페이스 설명

### 비동기 저장소 계약

- `Store`: 코루틴 기반 비동기 일회성 챌린지 상태 저장 특성으로, `async fn put(Self, Bytes, ttl_s~ : Int32)`(시드 및 초 단위 만료 시간 기록)와 `async fn del(Self, Bytes) -> Bool`(원자적 삭제 후 시드 유효성 반환)을 포함합니다
- `MemStore(max_entries?, now_ms?)`: 메모리 매핑 `Store` 참조 구현으로, 최대 항목 수 제한과 사용자 정의 클럭 콜백을 지원합니다

### 생성 및 검증 진입점

- `Config` / `Config::default()`: 캔버스 가로/세로 크기, 인코딩 품질, 만료 시간, 라운드 수 및 히트 허용 오차를 구성합니다
- `create_challenge(cfg, salt, seed)`: I/O 없는 순수 함수로, 모든 라운드를 포함하는 `Challenge`를 생성합니다
- `verify_clicks(cfg, salt, seed, clicks)`: I/O 없는 순수 함수로, 추가 할당 없이 클릭 좌표와 원형 영역 히트 상태를 검증합니다
- `Captcha(store, salt, config?)`: 배포 솔트 `salt`, 선택적 구성 `Config` 및 저장소 백엔드를 바인딩하고 파라미터를 검증합니다
- `Captcha::create_with_seed(seed)`: 비동기적으로 `Challenge`를 생성하고 `put(seed, ttl_s~)`를 통해 `store`에 기록합니다
- `Captcha::verify(seed, clicks)`: 원자적 `del(seed)` 소비 호출을 트리거하고 클릭 좌표를 검증합니다
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: 결정론적 레이아웃 알고리즘에 따라 모든 `Target`(중심 및 히트 반경)을 반환하고 좌표의 히트 여부를 판단합니다
- `generate_round(cfg, salt, seed, round_idx)`: 단일 라운드 `Round` 이미지와 SVG 안내를 독립적으로 렌더링합니다

### 상수 및 오류

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: 소금값, 시드, 기본 유효기간, 기본 최대 캐시 시드 수 및 최대 라운드 제약
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`를 포함하며 `message()` 메서드를 제공합니다.

## 아키텍처 설계

- 결정론적 암호학적 파생: [blake3](https://github.com/anydb-run/api/tree/main/blake3)의 `hash_uint64_block`을 사용하여 스칼라 레지스터 내에서 제로 할당으로 시드를 파생하고, `WyRand`와 결합하여 백엔드 간 히트 좌표의 일관성을 보장합니다.
- 하늘빛 배경과 입자 배치 처리: 입자 분포는 구조체 배열을 이용해 사인·코사인 위상 성분을 미리 계산합니다. Native 백엔드는 C/SIMD 확장으로 ARM64 NEON 및 x86_64 AVX2 하늘빛 렌더링과 분기 없는 광점 알리어싱을 가속하며, 나머지 백엔드는 스칼라 또는 SWAR 경로를 실행하고 경계 상자에 따라 보이지 않는 범위를 제거합니다.

## 성능 평가

${ ./bench.md }

벤치마크 프로그램과 소요 시간 프로파일링 구성은 [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench)를 참고하십시오.
