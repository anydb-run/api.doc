# icode/bench

MoonBit 직렬화 벤치마크 테스트 키트. 동일한 데이터셋에서 `icode`, `moonbitlang/protobuf` 및 표준 라이브러리 `@json`의 성능과 크기를 비교합니다.

## 테스트 데이터셋

- `log`: 1만 개의 구조화된 액세스 로그
- `mesh`: 2만 5천 개의 3D 삼각형 정점 메쉬
- `minecraft_savedata`: 500개의 심층 중첩 플레이어 세이브 데이터
- `mk48`: 1천 개의 실시간 엔티티 및 지형 업데이트 프레임

## 평가 실행

각각 Native 및 Wasm-GC 환경에서 release 벤치마크를 실행합니다:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

모든 인코딩/디코딩 왕복 검증 및 `@bench` 스모크 테스트를 실행합니다:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## 성능 프로파일링 및 차트 생성

Native Time Profiler 핫스팟 샘플을 수집합니다(macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC 텍스트 중간 코드(WAT)를 내보내 인라이닝 및 경계 검사를 분석합니다:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

로컬에서 미리 보거나 3개 라이브러리 비교 SVG 차트를 업로드하고 평가 문서를 업데이트합니다:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
