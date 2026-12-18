# hix/captcha/vk

Redis / Valkey 기반의 무상태 클릭 CAPTCHA 시드 저장 백엔드입니다.

[captcha](https://github.com/anydb-run/api/tree/main/captcha)의 `Store` 트레잇을 구현하여, 발급된 챌린지의 16진수 시드를 TTL이 있는 키로 Valkey 또는 Redis에 적고, 검증 시 원자적 삭제를 수행하여 리플레이를 방지합니다. 다중 인스턴스 서비스 및 Cloudflare Workers의 무상태 배포에 적합합니다.

CAPTCHA 미들웨어 및 와이어 프로토콜 포장은 [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)에서, Valkey 클라이언트는 [vk](https://github.com/anydb-run/api/tree/main/vk)에서 확인할 수 있습니다.

## 사용 예시

`moon.pkg`에서 다음과 같이 도입합니다:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor`를 구현하는 임의의 클라이언트 인스턴스를 전달하여 저장소를 구성하고 CAPTCHA 서비스에 연결합니다:

```moonbit
// Valkey 클라이언트 또는 Peer 클라이언트를 사용하여 저장소를 구성합니다 (기본 키 접두사는 "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## 인터페이스 설명

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` 기반 CAPTCHA 저장소를 생성하며, 기본 키 접두사는 `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>`를 실행하여 검증 대기 시드를 기록합니다
- `Store::del(seed)`: `DEL <prefix><hex_seed>`를 실행하여 시드를 소모하고 존재 여부를 반환하며, 하위 전송 또는 프로토콜 예외는 모두 `StoreError`로 변환됩니다
