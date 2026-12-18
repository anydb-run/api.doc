# captcha/bench

유광 입자 클릭 인증코드 생성, 입자 렌더링, WebP 애니메이션 인코딩 및 클릭 검증의 엔드투엔드 성능 벤치마크 툴킷.

핵심 라이브러리는 [captcha](https://github.com/anydb-run/api/tree/main/captcha)에 위치하며, 비교 지표는 핵심 라이브러리 문서의 성능 평가 섹션에서 확인할 수 있습니다.

## 실행 방식

Native 및 Wasm-GC 엔드투엔드 벤치마크 테스트 실행:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

MoonBit 및 Rust 엔드투엔드 비교 벤치마크 실행 및 결과 생성:

```bash
bun ./captcha/bench/script/run.js
```

샘플링 및 디스어셈블리 도구를 사용하여 핫스팟 함수 분석:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## 평가 항목

- 전체 생성 챌린지: 레이아웃 계획, 천광 보간, 입자 렌더링 및 WebP 애니메이션 인코딩을 포함한 총 소요 시간
- 입자 렌더링만: `targets` 레이아웃 및 프레임별 입자·배경 합성 소요 시간 분리 통계
- 타겟 추론만: 순수 BLAKE3 및 WyRand 좌표 파생 소요 시간 평가
- 클릭 검증: 스토리지 소비 및 원형 영역 히트 검증 소요 시간 평가
