# hix/captcha/vk

Sehemu ya nyuma ya kuhifadhi mbegu za uthibitisho wa kubonyeza isiyo na hali, inayotegemea Redis / Valkey.

Inatekeleza sifa ya `Store` ya [captcha](https://github.com/anydb-run/api/tree/main/captcha), huku ikihifadhi mbegu za hexadecimal za changamoto zilizotolewa kwenye Valkey au Redis kama ufunguo wenye TTL, na wakati wa uthibitisho ikafuta ufunguo kwa utendaji wa atomiki ili kuzuia kurushwa upya; inafaa kwa huduma zenye mifano mingi na uwekaji wa Cloudflare Workers usio na hali.

Kwa middleware ya uthibitisho na ufungashaji wa protokoli ya mistari, tazama [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); kwa mteja wa Valkey, tazama [vk](https://github.com/anydb-run/api/tree/main/vk).

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Weka mfano wowote wa mteja anayetekeleza `@vk_client.Executor` ili kujenga hifadhi na kuunganisha na huduma ya uthibitisho:

```moonbit
// Jenga hifadhi kwa kutumia mteja wa Valkey au mteja wa Peer (kiinushi cha chaguo-msingi cha ufunguo ni "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Maelezo ya kiolesura

- `VkCaptchaStore(exec, prefix?)`: Jenga hifadhi ya uthibitisho inayotegemea `@vk_client.Executor`; kiinushi cha chaguo-msingi cha ufunguo ni `"cap:"`
- `Store::put(seed, ttl_s~)`: Tekeleza `SET <prefix><hex_seed> 1 EX <ttl_s>` ili kuhifadhi mbegu inayotarajia kuthibitishwa
- `Store::del(seed)`: Tekeleza `DEL <prefix><hex_seed>` ili kutumia mbegu na kurudisha ikiwa ilikuwepo; hitilafu zozote za usafirishaji wa kiwango cha chini au protokoli hubadilishwa kuwa `StoreError`
