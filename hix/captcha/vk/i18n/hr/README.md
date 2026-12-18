# hix/captcha/vk

Stateless poslužitelj za pohranu sjemenki klik-CAPTCHA na temelju Redis / Valkey.

Implementira značajku `Store` iz [captcha](https://github.com/anydb-run/api/tree/main/captcha), piše heksadecimalne sjemenke izdanih izazova u Valkey ili Redis uz ključeve s TTL, a pri provjeri izvodi atomsko brisanje radi sprječavanja ponovne reprodukcije; prikladno je za usluge s više instanci i stateless implementacije u Cloudflare Workers.

Za middleware za CAPTCHA i omotavanje linijskog protokola pogledajte [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), a za Valkey klijent [vk](https://github.com/anydb-run/api/tree/main/vk).

## Primjer uporabe

Uvedite u `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Proslijedite instancu klijenta koja implementira `@vk_client.Executor` kako biste izgradili spremište i povezali ga s CAPTCHA servisom:

```moonbit
// Izgradite spremište pomoću Valkey klijenta ili Peer klijenta (zadani prefiks ključa je "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Opis sučelja

- `VkCaptchaStore(exec, prefix?)`: Izgrađuje CAPTCHA spremište na temelju `@vk_client.Executor`, zadani prefiks ključa je `"cap:"`
- `Store::put(seed, ttl_s~)`: Izvršava `SET <prefix><hex_seed> 1 EX <ttl_s>` radi upisivanja sjemenke koja treba provjeriti
- `Store::del(seed)`: Izvršava `DEL <prefix><hex_seed>` radi potrošnje sjemenke i vraća postoji li; pogreške prijenosa ili protokola na nižoj razini jedinstveno se pretvaraju u `StoreError`
