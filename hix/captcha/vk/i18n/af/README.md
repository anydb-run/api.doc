# hix/captcha/vk

'n Toestandslose stoormotor vir klik-verifikasiekode-seeds gebaseer op Redis / Valkey.

Implementeer die `Store`-eienskap van [captcha](https://github.com/anydb-run/api/tree/main/captcha): skryf die heksadesimale seeds van reeds uitgereikte uitdagings as sleutels met 'n TTL na Valkey of Redis, en voer tydens verifikasie 'n atomiese verwydering uit om herhaling aanvalle te voorkom. Dit is geskik vir dienste met verskeie instansies en toestandslose implementerings op Cloudflare Workers.

Sien [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) vir die verifikasiekode-middelware en draadprotokol-inkapseling, en [vk](https://github.com/anydb-run/api/tree/main/vk) vir die Valkey-kliënt.

## Gebruiksvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Voer enige kliëntinstansie wat `@vk_client.Executor` implementeer in om die stoor te konstrueer en dit aan die verifikasiekodiediens te koppel:

```moonbit
// Konstrueer die stoor met die Valkey-kliënt of Peer-kliënt (die standaard sleutelprefiks is "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Interfeitsbeskrywing

- `VkCaptchaStore(exec, prefix?)`: Konstrueer 'n verifikasiekodestoor gebaseer op `@vk_client.Executor`, met `"cap:"` as die standaard sleutelprefiks.
- `Store::put(seed, ttl_s~)`: Voer `SET <prefix><hex_seed> 1 EX <ttl_s>` uit om die seed wat geverifieer moet word, te skryf.
- `Store::del(seed)`: Voer `DEL <prefix><hex_seed>` uit om die seed te verbruik en gee terug of dit bestaan het; alle onderliggende oordrag- of protokoluitsonderings word eenvormig na `StoreError` omskep.
