# hix/cookie/psl

공개 접미사 목록 기반의 등록 가능 도메인 분석 및 Cookie 도메인 정책 확장.

내장 규칙 라이브러리를 기반으로 다단계 공개 접미사를 제거하고 포트 및 무효 문자를 검증하여 [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)에 서브도메인 간 Cookie 자동 공유를 위한 `CookieDomain` 전략을 제공합니다.

## 사용 예시

`moon.pkg`에서 임포트:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

요청의 등록 가능 도메인을 자동으로 추출하여 디바이스 Cookie를 공유합니다:

```moonbit
// api.example.com.cn의 Cookie Domain을 example.com.cn으로 자동 설정
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// 등록 가능 도메인을 개별적으로 분석 및 검증
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## 인터페이스 설명

- `auto_tld()`: 요청 도메인 기반으로 등록 가능 도메인(eTLD+1)을 동적으로 계산하는 `@cookie.CookieDomain` 전략을 반환하며, 단일 라벨 도메인, IP 또는 순수 공개 접미사인 경우 Host-Only로 폴백합니다
- `fixed(domain)`: 입력이 유효한 공개 접미사가 아닌 등록 가능 도메인인지 검증한 후, 통과 시 고정된 `@cookie.CookieDomain`을 생성하고, 그렇지 않으면 `@cookie.CookieError::BadDomain` 예외를 발생시킵니다
- `registrable_domain(host)`: 정규화된 호스트명(포트 제거, 마침표 제거, 소문자 변환)에 해당하는 eTLD+1을 분석하며, 입력이 IP, localhost, 순수 공개 접미사 또는 문법적으로 잘못된 경우 `None`을 반환합니다
