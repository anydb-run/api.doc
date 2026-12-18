# hix/captcha/vk

Tillståndslös backend för lagring av startvärden för klickreCAPTCHA baserad på Redis / Valkey.

Implementerar `Store`-egenskapen i [captcha](https://github.com/anydb-run/api/tree/main/captcha), skriver hex-kodade startvärden för utfärdade utmaningar till Valkey eller Redis med TTL-nycklar, utför atomär radering vid verifiering för att förhindra återuppspelning och är lämplig för tjänster med flera instanser samt tillståndslösa driftsättningar med Cloudflare Workers.

Se [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) för reCAPTCHA-middleware och linjeprotokollinkapsling samt [vk](https://github.com/anydb-run/api/tree/main/vk) för Valkey-klienten.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Skapa lagringen genom att skicka in en klient som implementerar `@vk_client.Executor` och anslut den till reCAPTCHA-tjänsten:

```moonbit
// Skapa lagringen med Valkey-klienten eller Peer-klienten (standardprefix för nycklar är "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Gränssnittsbeskrivning

- `VkCaptchaStore(exec, prefix?)`: Skapar en reCAPTCHA-lagring baserad på `@vk_client.Executor`, med `"cap:"` som standardprefix för nycklar
- `Store::put(seed, ttl_s~)`: Utför `SET <prefix><hex_seed> 1 EX <ttl_s>` för att skriva ett startvärde som ska verifieras
- `Store::del(seed)`: Utför `DEL <prefix><hex_seed>` för att förbruka startvärdet och returnera om det fanns. Eventuella fel i underliggande överföring eller protokoll omvandlas enhetligt till `StoreError`
