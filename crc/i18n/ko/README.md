# crc

순수 MoonBit로 구현된 순환 중복 검사(CRC) 라이브러리로, Native, Wasm-GC, Wasm 및 JS 타겟을 모두 지원합니다.

CRC16-XMODEM, CRC16-CCITT-FALSE를 내장하고, 병렬 테이블 조회로 최적화된 CRC32와 CRC32C를 제공합니다. 또한 증분 스트림 계산기와 GF(2) 행렬 병합 인터페이스도 제공합니다.

## 사용 예시

`moon.pkg`에 다음과 같이 도입합니다:

```moonbit
import {
  "anydb/api/crc",
}
```

일괄 계산하거나 청크 단위로 증분 계산하여 검사 합을 병합합니다:

```moonbit
// CRC16-XMODEM, CRC32, CRC32C를 일괄 계산
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// 청크 단위로 증분 계산 후 재설정하여 재사용
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// 원본 데이터 없이 두 데이터 구간의 검사 합을 병합
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## 알고리즘 및 특징

- 모든 인터페이스는 `BytesView`를 인자로 받으며, 슬라이스 단위로 읽을 때 복사 없이 처리합니다
- CRC32와 CRC32C는 슬라이스 테이블 조회 기반 메인 루프를 사용하며, 각 반복에서 여러 바이트를 동시에 처리하여 대용량 데이터 처리량을 향상시킵니다
- `crc32_combine`과 `crc32c_combine`은 GF(2) 행렬의 빠른 거듭제곱을 기반으로, 로그 시간 내에 분할된 검사 합을 병합합니다

## 인터페이스 설명

### 16비트 검사

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: 바이트 슬라이스 또는 순수 ASCII 문자열의 CRC16-XMODEM을 일괄 계산（초기값이 모두 0이며, 클러스터 슬롯 해싱에 적합）
- `crc16_ccitt(data)`: CRC16-CCITT-FALSE를 일괄 계산
- `Crc16::xmodem()` / `Crc16::ccitt()`: 증분 계산기를 생성하며, `update(chunk)`, `finalize()`, `reset()`과 함께 사용

### 32비트 검사

- `crc32(data)` / `crc32c(data)`: IEEE 802.3 및 Castagnoli 검사 합을 일괄 계산
- `Crc32::ieee()` / `Crc32::castagnoli()`: 증분 계산기를 생성하며, `update(chunk)`, `finalize()`, `reset()`과 함께 사용
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: 인접한 두 데이터의 검사 합을 연결된 데이터의 검사 합으로 병합

소스 코드와 테스트는 [crc](https://github.com/anydb-run/api/tree/main/crc)에서 확인할 수 있습니다.
