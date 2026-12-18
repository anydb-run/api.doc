# demo/app

타겟 크로스 풀스택 샘플 애플리케이션의 핵심 라우터 어셈블리 패키지로, Native 및 Cloudflare Workers 실행을 지원합니다.

코드 생성기에서 생성된 `/todo` 및 `/probe` RPC 서비스, 헬스 체크 엔드포인트 `/health`, 클릭 캡차, 디바이스 쿠키, 요청 본문 제한, CORS, 실제 IP 해석 및 트레이스 로그 미들웨어를 통합합니다.

샘플 인터페이스 정의는 [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) 및 [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe)를, 생성된 코드는 [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen)을 참조하십시오.

## 사용 예시

`moon.pkg`에서 다음과 같이 도입합니다:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

라우터 서비스를 빌드하여 호스트 HTTP 서버에 마운트합니다:

```moonbit
// 기본 메모리 캡차 저장소를 사용하여 서비스 인스턴스 빌드
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// 또는 사용자 정의 캡차 저장소를 명시적으로 전달 (예: @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

전체 통합 테스트를 실행하여 헬스 체크, 캡차, 일괄 RPC, 스트리밍 푸시 및 프로브 인터페이스를 검증합니다:

```bash
moon test demo/app
```

## 인터페이스 설명

- `DEFAULT_BODY_LIMIT`: 기본 요청 본문 바이트 상한으로, 1 MiB로 고정됩니다
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: 메모리 캡차 저장소를 사용하여 전체 `@srv.Service`를 빌드하며, 유효한 길이의 솔트가 제공되지 않으면 자동으로 무작위로 생성됩니다
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store`를 구현하는 임의의 저장소 백엔드를 사용하여 라우터 서비스를 빌드하며, 헬스 체크, 생성된 RPC 라우터 및 `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`를 순차적으로 마운트합니다
- `reset_demo_state()`: 샘플 메모리 내의 할 일 저장소 상태를 재설정합니다 (테스트 격리용)
