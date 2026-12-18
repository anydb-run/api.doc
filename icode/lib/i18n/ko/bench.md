[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)의 4개 데이터 세트(`log`, `mesh`, `minecraft_savedata`, `mk48`)를 기반으로 Native(Apple M2 Max)와 Wasm-GC(moonrun release) 환경에서 `icode`를 공식 `moonbitlang/protobuf` 및 표준 라이브러리 `@json`과 비교합니다:

- `moonbitlang/protobuf` 대비: 듀얼 타깃 직렬화 기하 평균 처리량 16.5배 향상, 역직렬화 10.8배 향상, 원본 크기 57.5% 감소
- `core/json` 대비: 듀얼 타깃 직렬화 기하 평균 처리량 23.6배 향상, 역직렬화 28.8배 향상, 원본 크기 87.6% 감소

![MoonBit 직렬화 및 역직렬화 처리량 비교(Native 및 Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit 인코딩 크기 비교(icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native(Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` 대비 기하 평균 처리량 향상: 직렬화 31.0배, 역직렬화 8.9배
- `core/json` 대비 기하 평균 처리량 향상: 직렬화 33.1배, 역직렬화 26.7배

- `log`(1만 건의 구조화된 로그): 직렬화 처리량 `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; 역직렬화 처리량 `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh`(2.5만 개의 3D 삼각형): 직렬화 처리량 `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; 역직렬화 처리량 `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata`(500개의 중첩된 플레이어 프로필): 직렬화 처리량 `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; 역직렬화 처리량 `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48`(1천 건의 엔티티 업데이트): 직렬화 처리량 `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; 역직렬화 처리량 `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC(moonrun · release)

- `moonbitlang/protobuf` 대비 기하 평균 처리량 향상: 직렬화 8.8배, 역직렬화 13.0배
- `core/json` 대비 기하 평균 처리량 향상: 직렬화 16.8배, 역직렬화 31.1배

- `log`(1만 건의 구조화된 로그): 직렬화 처리량 `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; 역직렬화 처리량 `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh`(2.5만 개의 3D 삼각형): 직렬화 처리량 `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; 역직렬화 처리량 `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata`(500개의 중첩된 플레이어 프로필): 직렬화 처리량 `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; 역직렬화 처리량 `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48`(1천 건의 엔티티 업데이트): 직렬화 처리량 `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; 역직렬화 처리량 `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### 인코딩 크기와 결정론적 요약

- `log`(1만 개 구조화 로그): `icode` 351.4 KiB(359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB(59.4% 절약), `json` 1.76 MiB(80.5% 절약)
- `mesh`(2.5만 개 3D 삼각형): `icode` 1.00 MiB(1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB(40.0% 절약), `json` 7.47 MiB(86.6% 절약)
- `minecraft_savedata`（500개 중첩 플레이어 프로필）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% 절감），`json` 1.64 MiB（90.0% 절감）
- `mk48`（1,000개 엔티티 업데이트）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% 절감），`json` 9.21 MiB（90.9% 절감）
