# hix/captcha/vk

Ein tilstandslaus backend for lagring av frø til klikkverifikasjon basert på Redis / Valkey.

Implementerer `Store`-egenskapen i [captcha](https://github.com/anydb-run/api/tree/main/captcha), skriv det heksadesimale frøet for utferda utfordringar inn i Valkey eller Redis med nøklar med TTL, og utfører atomær sletting ved verifisering for å hindre gjenspeling. Løysinga eignar seg for tenester med fleire instansar og tilstandslaus utrulling med Cloudflare Workers.

Sjå [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) for kapsling av verifikasjonsmidlaren og linjeprotokollen, og [vk](https://github.com/anydb-run/api/tree/main/vk) for Valkey-klienten.

## Brukareksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Overfør ein klientinstans som implementerer `@vk_client.Executor` for å konstruere lagringa og kople han til verifikasjonstenesta:

```moonbit
// Konstruer lagringa med Valkey-klienten eller Peer-klienten (standardprefikset for nøklar er "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Grensesnittspesifikasjon

- `VkCaptchaStore(exec, prefix?)`: Konstruerer ein verifikasjonslagring basert på `@vk_client.Executor`, med `"cap:"` som standardprefiks for nøklar.
- `Store::put(seed, ttl_s~)`: Utfører `SET <prefix><hex_seed> 1 EX <ttl_s>` for å skrive inn frøet som skal verifiserast.
- `Store::del(seed)`: Utfører `DEL <prefix><hex_seed>` for å forbruke frøet og returnerer om det finst. Eventuelle feil i underliggjande overføring eller protokoll blir konsekvent konverterte til `StoreError`.
