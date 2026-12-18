# hix/captcha/vk

Бекэнди беҳолати нигоҳдории тоҳирҳои тасдиқкунии кликӣ дар асоси Redis / Valkey.

Хусусияти `Store`-и [captcha](https://github.com/anydb-run/api/tree/main/captcha)-ро амалӣ мекунад: тоҳирҳои шонздаҳии чаллангҳои аллакай додашударо бо калидаи дорои TTL ба Valkey ё Redis менависад ва ҳангоми санҷиш несткунии атомиро иҷро карда, такроран истифодаро пешгирӣ мекунад. Барои хидматҳои чандин-инстансӣ ва ҷойгиркунии беҳолати Cloudflare Workers мувофиқ аст.

Барои миёнаравии тасдиқкунандаҳо ва муҳоссаи протоколи хаттӣ ба [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), барои муштарии Valkey ба [vk](https://github.com/anydb-run/api/tree/main/vk) нигаред.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Ягон намунаи муштариро, ки `@vk_client.Executor`-ро амалӣ мекунад, интиқол диҳед, то захисаро созед ва ба хидмати тасдиқкунандаҳо пайваст кунед:

```moonbit
// Сохтани захира бо муштарии Valkey ё Peer (префикси фардии калид — "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Шарҳи интерфейсҳо

- `VkCaptchaStore(exec, prefix?)`: захираи тасдиқкунандаҳоро дар асоси `@vk_client.Executor` месозад; префикси фардии калид — `"cap:"`
- `Store::put(seed, ttl_s~)`: амалиёти `SET <prefix><hex_seed> 1 EX <ttl_s>`-ро иҷро карда, тоҳирро барои санҷиш менависад
- `Store::del(seed)`: амалиёти `DEL <prefix><hex_seed>`-ро иҷро карда, тоҳирро истеъмол мекунад ва мавҷуд будан ё набудани онро бармегардонад; ҳар гуна хатои интиқол ё протокол дар қабати поёнӣ ба `StoreError` табдил дода мешавад
