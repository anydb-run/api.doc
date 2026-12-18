# hix/captcha/vk

Redis / Valkey põhinev staatusetu klõpsatuse kontrollkoodi seemnete salvestustagala.

Rakendab [captcha](https://github.com/anydb-run/api/tree/main/captcha) `Store` omadust: kirjutab väljastatud väljakutsete kuuekümnendsüsteemis seemned TTL-klahviga Valkey või Redisse ning kontrollimisel teeb atomilise kustutamise, et vältida taasesitamist. Sobib mitme instantsiga teenustele ja Cloudflare Workersi staatusetutele juurutustele.

Kontrollkoodi vahetarkvara ja jooneprotokollipakendamine: vt [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); Valkey klient: vt [vk](https://github.com/anydb-run/api/tree/main/vk).

## Kasutusnäide

Importi failis `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Edasta mis tahes `@vk_client.Executor`-i rakendava kliendiinstantsi, et konfigureerida salvestus ja ühendada kontrollkooditeenusega:

```moonbit
// Ehitada salvestus Valkey kliendi või Peer kliendiga (vaikimisi klahvi eesliide on "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Liidese kirjeldus

- `VkCaptchaStore(exec, prefix?)`: loob `@vk_client.Executor`-il põhineva kontrollkoodisalvestuse; vaikimisi klahvi eesliide on `"cap:"`
- `Store::put(seed, ttl_s~)`: täidab käsu `SET <prefix><hex_seed> 1 EX <ttl_s>`, et salvestada kontrollimist ootav seeme
- `Store::del(seed)`: täidab käsu `DEL <prefix><hex_seed>`, tarbib seemne ja tagastab, kas see eksisteeris; aluskihi ülekande- või protokollevirused teisendatakse ühtselt `StoreError`-iks
