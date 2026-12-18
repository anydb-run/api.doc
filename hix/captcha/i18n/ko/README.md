# hix/captcha

`hix` RPC 서버를 위한 클릭 인증 코드 미들웨어 및 라인 프로토콜 캡슐화.

HTTP 라우팅 미들웨어를 마운트하면 `POST /captcha` 문제 배포를 자동으로 처리하며, RPC 처리 함수에서 `extract_captcha`를 호출할 때 배치 요청 확장 페이로드에서 사용자 클릭 좌표를 디코딩하고 하위 검증 로직을 호출합니다. 검증 실패 또는 누락 시 자동으로 새 문제와 `Captcha` 상태 프레임을 배포합니다.

하위 입자 인증 코드 엔진은 [captcha](https://github.com/anydb-run/api/tree/main/captcha)를, Valkey/Redis 기반 상태 없는 시드 저장소는 [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)를 참조하십시오.

## 사용 예시

`moon.pkg`에 도입:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

인증 코드 미들웨어를 마운트하고 보호된 RPC 엔드포인트에서 검증을 추출:

```moonbit
// 하위 인증 코드 인스턴스를 초기화하고 미들웨어를 마운트합니다(기본적으로 POST /captcha를 리스닝).
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// 인간-기계 인증이 필요한 RPC 인터페이스 내부에서 추출기를 호출합니다.
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## 인터페이스 설명

### 미들웨어 및 추출기

- `DEFAULT_CAPTCHA_PATH`: 기본 챌린지 생성 라우팅 경로 `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: 클릭 답변 확장 페이로드의 최대 허용 바이트 수
- `CaptchaLayer(cap, path?)`: `@srv.Layer`를 구현하여 `POST <path>`를 가로채고 `icode`로 인코딩된 챌린지를 반환하며 `Cache-Control: no-store`를 설정합니다. 동시에 하위 RPC에 검증 백엔드를 주입합니다.
- `Captcha()`: 인증 코드 통과 표시 타입
- `extract_captcha(ctx)`: `ctx.captcha_answer()`에서 클릭 답변을 디코딩하고 검증합니다(동일 배치 내에서 한 번만 검증). 누락 또는 검증 실패 시 새 챌린지를 생성하고 인코딩된 페이로드를 포함한 `Status(Captcha, ...)`를 발생시킵니다.

### 라인 프로토콜 및 인코딩 보조

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: 고정 길이 16바이트 인증 코드 시드 래퍼 타입
- `WireKind` / `WireRound` / `WireChallenge`: 프론트엔드 `Captcha.hix`와 정렬된 챌린지 라인 프로토콜 구조체로, `icode_encode()` 및 `icode_decode(bytes, limit?)`를 지원합니다.
- `ClickAnswer`: 프론트엔드가 제출한 답변 구조로, `seed`와 `clicks` 좌표 배열을 포함합니다.
- `encode_challenge(ch)`: `@captcha.Challenge`를 `WireChallenge`로 변환하고 바이트로 인코딩합니다.
- `decode_click_answer(bytes)`: 클라이언트 답변을 디코딩하고 `(seed, Array[@captcha.Click])`를 반환합니다.
