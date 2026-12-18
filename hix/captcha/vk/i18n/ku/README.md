# hix/captcha/vk

Backendê hilanîna tohumên koda dînamîk a guhdarîkirinê ya bê-dewlemendî li ser Redis / Valkey.

Taybetmendiya `Store` ya [captcha](https://github.com/anydb-run/api/tree/main/captcha) pêk tîne; tohumên heksadesî yên challenge-ên hatine weşandin bi mifteya bi TTL ve li Valkey an Redis dinivîse, û di dema piştrastkirinê de ji bo pêşîgirtina li re-plays bi awayekî atomî jê dikeve; guncaw e ji bo xizmetên pir-instance û belavkirina bê-dewlemendî ya Cloudflare Workers.

Ji bo navgînê koda dînamîk û pakêtkirina protokola xêzî, binêre [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); ji bo mûşteriyê Valkey, binêre [vk](https://github.com/anydb-run/api/tree/main/vk).

## Mînaka bikaranînê

Di `moon.pkg` de bide navxistin:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Instanceyek ji mûşteriyekê ku `@vk_client.Executor` pêk tîne derbas bike da ku depoyê ava bike û bi xizmeta koda dînamîk ve bihêle:

```moonbit
// Bi mûşteriyê Valkey an mûşteriyê Peer depoyê ava bike (pêşgira mifteya bingehîn "cap:" e)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Şiroveya navberê

- `VkCaptchaStore(exec, prefix?)`: depoyeke koda dînamîk ya li ser `@vk_client.Executor` ava dike, pêşgira mifteya bingehîn `"cap:"` e
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` pêk tîne û tohuma ku divê were piştrastkirin dinivîse
- `Store::del(seed)`: `DEL <prefix><hex_seed>` pêk tîne, tohumê bi kar tîne û vegerîne ka hebû an na; hemû xeletiyên veguhastinê an protokolan yên bingehîn bi yek awayî tên veguherandin bo `StoreError`
