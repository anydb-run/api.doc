# hix/captcha/vk

En tilstandsfrå lagringsbackend for klikkverifikasjonskoder basert på Redis / Valkey.

Implementerer `Store`-egenskapen til [captcha](https://github.com/anydb-run/api/tree/main/captcha) ved å skrive utstedte utfordringsfrø i hexadecimalt format til Valkey eller Redis med en nøkkel med TTL. Ved verifisering utføres en atomær sletting for å forhindre gjentakelsesangrep. Egnet for tjenester med flere instanser og tilstandsfrå distribusjoner med Cloudflare Workers.

Se [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) for verifikasjonskodemellagware og inkapsling av linjeprotokollen, samt [vk](https://github.com/anydb-run/api/tree/main/vk) for Valkey-klienten.

## Brukseksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Overfør en klientinstans som implementerer `@vk_client.Executor` for å opprette lagringen og koble den til verifikasjonstjenesten:

```moonbit
// Opprett lagringen med Valkey-klienten eller Peer-klienten (standard nøkkelprefiks er "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Grensesnittbeskrivelse

- `VkCaptchaStore(exec, prefix?)`: Oppretter en verifikasjonskodelagring basert på `@vk_client.Executor`. Standard nøkkelprefiks er `"cap:"`
- `Store::put(seed, ttl_s~)`: Utfører `SET <prefix><hex_seed> 1 EX <ttl_s>` for å skrive frøet som skal verifiseres
- `Store::del(seed)`: Utfører `DEL <prefix><hex_seed>` for å forbruke frøet og returnerer om det fantes. Eventuelle feil i underliggende overføring eller protokoll konverteres konsekvent til `StoreError`
