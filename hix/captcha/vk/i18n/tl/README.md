# hix/captcha/vk

Stateless na storage backend para sa seed ng click captcha na nakabase sa Redis / Valkey.

Ipinapatupad nito ang `Store` trait ng [captcha](https://github.com/anydb-run/api/tree/main/captcha), kung saan isinusulat ang hexadecimal seed ng mga na-isyung challenge sa Valkey o Redis gamit ang key na may TTL, at nagsasagawa ng atomic deletion habang nagbe-verify para maiwasan ang replay. Angkop ito para sa mga multi-instance service at stateless na deployment sa Cloudflare Workers.

Tingnan ang [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) para sa captcha middleware at line protocol encapsulation, at ang [vk](https://github.com/anydb-run/api/tree/main/vk) para sa Valkey client.

## Halimbawa ng Paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Magpasa ng anumang client instance na nagpapatupad ng `@vk_client.Executor` para buuin ang storage at ikonekta sa captcha service:

```moonbit
// Buuin ang storage gamit ang Valkey client o Peer client (ang default key prefix ay "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Paliwanag ng Interface

- `VkCaptchaStore(exec, prefix?)`: Bumubuo ng captcha storage na nakabase sa `@vk_client.Executor`, na may default key prefix na `"cap:"`
- `Store::put(seed, ttl_s~)`: Isinasagawa ang `SET <prefix><hex_seed> 1 EX <ttl_s>` para isulat ang seed na kailangang i-verify
- `Store::del(seed)`: Isinasagawa ang `DEL <prefix><hex_seed>` para gamitin ang seed at ibalik kung umiiral ito; anumang error sa underlying transport o protocol ay pare-parehong pinapalit sa `StoreError`
