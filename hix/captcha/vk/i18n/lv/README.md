# hix/captcha/vk

Stāvokli neuzglabājošs klikšķu pārbaudes kodu sēklu glabāšanas aizmugurējais risinājums, kas balstīts uz Redis / Valkey.

Realizē [captcha](https://github.com/anydb-run/api/tree/main/captcha) `Store` saskarni, ierakstot jau izsniegtu izaicinājumu heksadecimālo sēklu Valkey vai Redis atklāslīgo atslēgā ar TTL un pārbaudes laikā atomāri to izdzēšot, lai novērstu atkārtotu atskaņošanu; piemērots pakalpojumiem ar vairākiem instancēm un stāvokli neuzglabājošai izvietošanai ar Cloudflare Workers.

Pārbaudes kodu starpprogrammatūras un līnijas protokola ietīšanas risinājums skat. [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), bet Valkey klients — [vk](https://github.com/anydb-run/api/tree/main/vk).

## Lietošanas piemērs

Importējiet failā `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Ievadiet jebkuru klientu, kas īsteno `@vk_client.Executor`, lai izveidotu glabātuvi un pievienotu to pārbaudes kodu pakalpojumam:

```moonbit
// Izveidojiet glabātuvi, izmantojot Valkey klientu vai Peer klientu (pamatnes prefikss ir "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Saskarnes apraksts

- `VkCaptchaStore(exec, prefix?)`: izveido pārbaudes kodu glabātuvi, kas balstīta uz `@vk_client.Executor`; pamatnes prefikss ir `"cap:"`.
- `Store::put(seed, ttl_s~)`: izpilda `SET <prefix><hex_seed> 1 EX <ttl_s>`, lai ierakstītu pārbaudei paredzēto sēklu.
- `Store::del(seed)`: izpilda `DEL <prefix><hex_seed>`, lai patērētu sēklu un atgrieztu informāciju par tās esamību; visas zemāka līmeņa pārraides vai protokola kļūdas tiek vienoti pārveidotas par `StoreError`.
