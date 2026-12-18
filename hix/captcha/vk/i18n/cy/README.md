# hix/captcha/vk

Unwedd storio hadau cadarnhad clicio heb dymor, seiliedig ar Redis / Valkey.

Weithreda nodwedd `Store` [captcha](https://github.com/anydb-run/api/tree/main/captcha), gan ysgrifennu hadau hexadegol heriau a allywyrwyd i Valkey neu Redis â allweddi TTL, a chynnal dileu atomig wrth wirio i atal ailchwarae; yn addas ar gyfer gwasanaethau aml-enghraifft a chyflwyniadau heb dymor Cloudflare Workers.

Gweler [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) ar gyfer meddalwedd canolradd y cadarnhad clicio a'i ymgorfforiad protocol llinell, a [vk](https://github.com/anydb-run/api/tree/main/vk) ar gyfer cleient Valkey.

## Enghraifft o ddefnydd

Yn `moon.pkg`, mewnbynnwch:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Cyflwynwch enghraifft cleient sy'n gweithredu `@vk_client.Executor` i adeiladu'r storio a'i gysylltu â'r gwasanaeth cadarnhad clicio:

```moonbit
// Adeiladu storio â chleient Valkey neu gleient Peer (y rhagflaen allweddi rhagosol yw "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Disgrifiad o'r rhyngwyneb

- `VkCaptchaStore(exec, prefix?)`: Adeiladu storio cadarnhad clicio sy'n seiliedig ar `@vk_client.Executor`, gyda'r rhagflaen allweddi rhagosol `"cap:"`
- `Store::put(seed, ttl_s~)`: Gweithredu `SET <prefix><hex_seed> 1 EX <ttl_s>` i ysgrifennu'r had a dylid ei wirio
- `Store::del(seed)`: Gweithredu `DEL <prefix><hex_seed>` i ddefnyddio'r had a dychwelyd a oedd yn bodoli; trosglwyddir unrhyw broblemau trosglwyddo neu protocol yn `StoreError`
