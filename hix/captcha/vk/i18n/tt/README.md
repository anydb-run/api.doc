# hix/captcha/vk

Redis / Valkey нигезендәге хәлсез басу капчаһы башлангыч кыйммәтләрен саклау бэкенды.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) проектының `Store` үзенчәлеген гамәлгә ашыра: чыгарылган чалышларның уналтылык башлангыч кыйммәтләрен TTLле ачкычлар рәвешендә Valkey яки Redisка языла, ә тикшерү вакытында кабат кулланылудан саклау өчен атомар бетерү үтәрелә; берничә инстанслы сервисларга һәм Cloudflare Workers хәлсез урнаштыруларына туры килә.

Капча урта программасы һәм сызыкча протокол төрләндерүе турында [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) проектында, ә Valkey клиенты турында [vk](https://github.com/anydb-run/api/tree/main/vk) проектында карагыз.

## Куллану мисалы

`moon.pkg` файлына кертегез:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` гамәлгә ашкыручы теләсә нинди клиент инстансын тапшырып, саклагыч төзегез һәм капча сервисына тоташтырыгыз:

```moonbit
// Valkey яки Peer клиентлары ярдәмендә саклагыч төзегез (стандарт ачкыч префиксы — "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Интерфейс аңлатмасы

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` нигезендә капча саклагычы төзи; стандарт ачкыч префиксы — `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` белән тикшерелергә тиешле башлангыч кыйммәтне яза
- `Store::del(seed)`: `DEL <prefix><hex_seed>` белән башлангыч кыйммәтне кулланып бетерә һәм аның булу-булмавын кайтара; аскы катламдагы тапшыру яки протокол хаталары бердәй рәвештә `StoreError`га әверелә
