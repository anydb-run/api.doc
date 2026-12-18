# hix/captcha/vk

Заден бездржавно складиште за семки на капча со кликнување, заснован на Redis / Valkey.

Го имплементира карактеристиката `Store` на [captcha](https://github.com/anydb-run/api/tree/main/captcha), запишувајќи ги хексадецималните семки на веќе издадените предизвици во Valkey или Redis како клучеви со TTL, а при верификација извршува атомско бришење за спречување повторна употреба. Погоден е за услуги со повеќе инстанци и бездржавни деплојманти на Cloudflare Workers.

За мидлверот за капча и обвивката на линискиот протокол, видете [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), а за Valkey-клиентот видете [vk](https://github.com/anydb-run/api/tree/main/vk).

## Пример за употреба

Вклучете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Проминете инстанца на клиент што ја имплементира `@vk_client.Executor` за да го конструирате складиштето и да го поврзете со услугата за капча:

```moonbit
// Конструирајте складиште со Valkey-клиент или Peer-клиент (стандарден префикс на клучот е "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Опис на интерфејсот

- `VkCaptchaStore(exec, prefix?)`: Конструира складиште за капча засновано на `@vk_client.Executor`, со стандарден префикс на клучот `"cap:"`
- `Store::put(seed, ttl_s~)`: Извршува `SET <prefix><hex_seed> 1 EX <ttl_s>` за да го запише семето што чека верификација
- `Store::del(seed)`: Извршува `DEL <prefix><hex_seed>` за да го потроши семето и враќа дали постоело; сите грешки при пренос или протокол на долно ниво се претвораат единствено во `StoreError`
