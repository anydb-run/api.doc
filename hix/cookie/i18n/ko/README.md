# hix/cookie

상태 없는 디바이스 Cookie(기본 이름 `i`) 발급, 자동 갱신 및 비동기 사용자 식별 추출 미들웨어입니다.

각 디바이스 식별자는 16바이트 암호학적 난수와 3바이트 발급 일수를 26자 base64url 문자열로 인코딩하며, 첫 방문 시 `HttpOnly` 장기간 Cookie를 자동으로 발급하고, 갱신 간격에 도달하면 자동으로 롤링 갱신을 수행하며, 필요 시 사용자 세션 ID를 지연 로딩할 수도 있습니다.

공개 접미사 목록을 기반으로 등록 가능한 도메인(eTLD+1)을 자동으로 추출하여 서브도메인 간 Cookie를 공유하려면 [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl)을 함께 사용하세요.

## 사용 예제

`moon.pkg`에서 도입:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

미들웨어를 구성하고 RPC 처리 함수에서 디바이스 및 사용자 식별을 추출합니다:

```moonbit
// 사용자 식별 조회 콜백을 갖춘 미들웨어 생성
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL 반환 시 게스트, 0이 아닌 값은 로그인된 사용자 ID를 의미합니다
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC 처리 함수에서 필요 시 추출 (동일 배치 내 결과는 자동 캐싱)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## 인터페이스 설명

### 미들웨어 및 도메인 정책

- `CookieI()`: 기본 디바이스 Cookie 미들웨어 생성 (이름 `"i"`, 현재 도메인만, 기본 12일 갱신)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: 비동기 사용자 식별 해석 콜백을 생성하고 연결하며, 후자는 `@srv.Request`를 추가로 수신합니다
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie 이름, 도메인 정책, `Secure` 속성 및 `X-Forwarded-Host` 신뢰 여부를 설정합니다
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: 갱신 간격 및 시계 소스를 설정합니다
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: 기존 인스턴스에 비동기 사용자 식별 해석기를 설정하거나 교체합니다
- `CookieI::wrap(next)`: `@srv.Layer`를 구현하여 디바이스 식별자와 조회 콜백을 요청 속성에 주입하고 필요 시 `Set-Cookie`를 작성합니다
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, 고정 도메인 또는 사용자 지정 해석의 `Domain` 정책을 정의합니다

### 식별 추출 및 데이터 유형

- `extract_device(ctx)`: 현재 배치의 `DeviceId`를 추출하며, 미들웨어가 연결되지 않으면 임시로 새 식별자를 생성합니다
- `extract_guest_uid(ctx)`: 설정된 조회 콜백을 호출하여 `GuestUid`를 추출합니다 (미로그인 시 `0`), `extract_uid`와 배치 내 캐시를 공유합니다
- `extract_uid(ctx)`: 로그인된 사용자의 `Uid`를 추출하며, 조회 결과가 `0`이면 `NeedSignin` 상태 오류를 발생시킵니다
- `DeviceId`: `to_bytes()`, `to_base64()`(22자 라우팅 키), `is_new()`, `is_renewed()`를 제공합니다
- `Uid` / `GuestUid`: 사용자 식별 포장 유형으로, `val()`을 통해 `UInt64` 식별자를 가져옵니다
- `CookieError`: 구성 검증 오류로, `BadDomain`, `BadName` 및 `message()`을 포함합니다

### 인코딩 및 상수 유틸

- `b64url_encode(data)` / `b64url_decode(str)`: 패딩 없는 base64url 인코딩/디코딩
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: 도메인 정규화 및 문법 검증 보조 함수
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie 기본 이름, 기본 갱신 초, 디바이스 식별자 바이트 수 및 유효기간 상한 상수
