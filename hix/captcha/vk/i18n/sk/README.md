# hix/captcha/vk

Bezstavové úložisko semien klikacích overovacích kódov založené na Redis / Valkey.

Implementuje rozhranie `Store` z [captcha](https://github.com/anydb-run/api/tree/main/captcha), zapisuje hexadecimálne semienka už vydaných výziev do Valkey alebo Redis ako kľúče s TTL a pri overovaní vykoná atomické odstránenie proti opätovnému použitiu. Vhodné pre služby s viacerými inštanciami aj bezstavové nasadenie v Cloudflare Workers.

Middleware pre overovacie kódy a obalenie líniového protokolu nájdete v [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), klienta Valkey v [vk](https://github.com/anydb-run/api/tree/main/vk).

## Príklad použitia

Importujte ho v súbore `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Odovzdajte ľubovoľnú inštanciu klienta implementujúcu `@vk_client.Executor` na vytvorenie úložiska a pripojenie k službe overovacích kódov:

```moonbit
// Vytvorte úložisko pomocou klienta Valkey alebo Peer (predvolený prefix kľúčov je "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Popis rozhrania

- `VkCaptchaStore(exec, prefix?)`: Vytvorí úložisko overovacích kódov založené na `@vk_client.Executor`, predvolený prefix kľúčov je `"cap:"`
- `Store::put(seed, ttl_s~)`: Vykoná `SET <prefix><hex_seed> 1 EX <ttl_s>` a zapíše semienko čakajúce na overenie
- `Store::del(seed)`: Vykoná `DEL <prefix><hex_seed>`, spotrebuje semienko a vráti, či existovalo. Všetky chyby prenosu alebo protokolu na nižšej úrovni sa jednotne prevádzajú na `StoreError`
