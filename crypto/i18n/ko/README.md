# crypto

순수 MoonBit로 구현된 암호화 프리미티브 및 랜덤 바이트 확장 라이브러리로, Native와 Wasm-GC 타겟을 모두 지원하며 런타임 내장 암호학 바인딩에 대한 의존성이 없습니다.

SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 및 상수 시간 비교를 지원하여 PostgreSQL SCRAM-SHA-256 / MD5 인증 및 다이제스트 인코딩 요구사항을 충족합니다. Native 환경에서는 플랫폼 암호화 인터페이스를 통해 시스템 엔트로피 소스로부터 랜덤 바이트를 읽어오고, Cloudflare Workers와 같은 Wasm-GC 호스트 환경에서는 훅을 통해 호스트의 랜덤 소스를 주입할 수 있습니다.

## 사용 예시

`moon.pkg`에 다음과 같이 도입합니다.

```moonbit
import {
  "anydb/api/crypto",
}
```

메시지 다이제스트를 계산하고 키를 파생한 후 상수 시간으로 검증합니다.

```moonbit
// SHA-256 및 HMAC-SHA256 다이제스트 계산
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 규격에 따라 PBKDF2 키 파생 실행
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// 상수 시간 비교를 통해 시간 기반 사이드 채널 공격 방지
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

운영체제의 랜덤 장치가 없는 환경(Cloudflare Workers 등)에서는 시작 시 호스트의 랜덤 소스를 등록합니다.

```moonbit
// 호스트가 제공하는 암호학 등급의 랜덤 바이트 생성기 주입
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## 인터페이스 설명

### 다이제스트 및 인증 알고리즘

- `sha256(data)` / `sha256_hex(data)`: SHA-256 원시 바이트 또는 16진수 문자열을 계산합니다.
- `sha1(data)` / `sha1_hex(data)`: SHA-1 원시 바이트 또는 16진수 문자열을 계산합니다(스크립트 다이제스트 검증 및 핸드셰이크 계산 등).
- `hmac_sha256(key, msg)`: HMAC-SHA256 메시지 인증 코드를 계산합니다.
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 파생 키를 계산합니다.
- `md5(data)` / `md5_hex(data)`: MD5 다이제스트를 계산하며, PostgreSQL의 기존 MD5 인증에 사용됩니다.
- `constant_time_eq(a, b)`: 고정 길이 바이트 슬라이스를 상수 시간에 비교합니다.

### 인코딩 및 보안 랜덤

- `hex_encode(data)` / `hex_decode(str)`: 소문자 16진수 인코딩 및 엄격하게 짝수 길이의 ASCII 16진수 디코딩을 수행하며, 형식이 올바르지 않으면 `CryptoError`를 발생시킵니다.
- `base64_encode(data)` / `base64_decode(str)`: 표준 Base64 인코딩 및 디코딩을 수행하며, 형식이 올바르지 않으면 `CryptoError`를 발생시킵니다.
- `base64url_encode(data)` / `base64url_decode(str)`: 패딩이 없는 URL 안전 Base64(RFC 4648) 인코딩 및 디코딩을 수행하며, 마지막 비트를 검증하고 입력이 올바르지 않으면 `CryptoError`를 발생시킵니다.
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: 보안 랜덤 바이트를 가져오거나, 사용자 정의 랜덤 소스 훅을 등록하거나, 현재 환경에 사용 가능한 CSPRNG가 있는지 확인합니다.

소스 코드 및 단위 테스트는 [crypto](https://github.com/anydb-run/api/tree/main/crypto)에서 확인할 수 있습니다.
