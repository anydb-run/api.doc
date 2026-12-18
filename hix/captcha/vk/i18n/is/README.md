# hix/captcha/vk

Ástandalaust bakenda geymslu fyrir fræji smellvottorða, byggt á Redis / Valkey.

Innleiðir `Store`-eiginleikann í [captcha](https://github.com/anydb-run/api/tree/main/captcha), skrifar sextíundarfræji útgefinna áskorana sem lykla með TTL í Valkey eða Redis, og framkvæmir atómgilda eyðingu við staðfestingu til að koma í veg fyrir endurupptöku. Hentar þjónustum með mörg dæmi og ástandalausrar útplana á Cloudflare Workers.

Sjá [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) fyrir vottorðarmiðlægi og línuprótolímslúringar, og [vk](https://github.com/anydb-run/api/tree/main/vk) fyrir Valkey-þjón.

## Dæmi um notkun

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Sendið inn hvaða viðmótsdæmi sem er af `@vk_client.Executor` til að búa til geymslu og tengja hana við vottorðsþjón:

```moonbit
// Búðu til geymslu með Valkey-þjóni eða Peer-þjóni (sjálfgefinn lyklaforskeyti er "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Skýring á viðmóti

- `VkCaptchaStore(exec, prefix?)`: Býr til vottorðsgeymslu sem byggist á `@vk_client.Executor`; sjálfgefinn lyklaforskeyti er `"cap:"`
- `Store::put(seed, ttl_s~)`: Framkvæmir `SET <prefix><hex_seed> 1 EX <ttl_s>` til að skrifa fræi sem bíður staðfestingar
- `Store::del(seed)`: Framkvæmir `DEL <prefix><hex_seed>` til að eyða fræinu og skila því hvort það var til; villur í undirliggjandi miðlun eða prótoli eru öll umbreyttar í `StoreError`
