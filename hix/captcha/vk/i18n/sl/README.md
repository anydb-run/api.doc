# hix/captcha/vk

Backend za shranjevanje semen klikov CAPTCHA brez stanja, ki temelji na Redisu / Valkeyju.

Implementira značilnost `Store` iz [captcha](https://github.com/anydb-run/api/tree/main/captcha); šestnajstištevčno seme že izdanih izzivov zapiše v Valkey ali Redis kot ključ z TTL-jem in med preverjanjem atomsko izbriše seme, da prepreči ponovno predvajanje. Primerno za storitve z več instancami in brezstanjske razporejitve v Cloudflare Workers.

Vmesnik za CAPTCHA in ovoj za linijski protokol sta opisana v [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), odjemalec Valkey pa v [vk](https://github.com/anydb-run/api/tree/main/vk).

## Primer uporabe

V `moon.pkg` uvozite:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Za ustvarjanje shrambe in povezavo s storitvijo CAPTCHA predajte poljubno instanco odjemalca, ki implementira `@vk_client.Executor`:

```moonbit
// Ustvarite shrambo z odjemalcem Valkey ali Peer (privzeta predpona ključa je "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Opis vmesnika

- `VkCaptchaStore(exec, prefix?)`: ustvari shrambo za CAPTCHA, ki temelji na `@vk_client.Executor`; privzeta predpona ključa je `"cap:"`
- `Store::put(seed, ttl_s~)`: izvede `SET <prefix><hex_seed> 1 EX <ttl_s>` in shrani seme za preverjanje
- `Store::del(seed)`: izvede `DEL <prefix><hex_seed>`, porabi seme in vrne, ali je bilo ključ prisoten; vse napake pri prenosu ali protokolu se pretvorijo v `StoreError`
