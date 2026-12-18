# hix/captcha/vk

En tilstandsfraværende backend til lagring af frø til klik-bekræftelseskoder baseret på Redis / Valkey.

Implementerer `Store`-egenskaben i [captcha](https://github.com/anydb-run/api/tree/main/captcha), skriver de hexadecimale frø for udstedte udfordringer ind i Valkey eller Redis som TTL-nøgler og udfører atomar sletning ved verifikation for at forhindre replay. Egnet til multinstans-tjenester og tilstandsfraværende implementering med Cloudflare Workers.

Se [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) for middleware til bekræftelseskoder og linjeprotokolindpakning samt [vk](https://github.com/anydb-run/api/tree/main/vk) for Valkey-klienten.

## Brugseksempel

Indfør i `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Overfør en klientinstans, der implementerer `@vk_client.Executor`, for at konstruere lageret og tilslutte det til bekræftelseskodetjenesten:

```moonbit
// Konstruer lageret med Valkey-klienten eller Peer-klienten (standardnøglepræfikset er "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Grænsefladebeskrivelse

- `VkCaptchaStore(exec, prefix?)`: Konstruer et bekræftelseskodelager baseret på `@vk_client.Executor`, standardnøglepræfikset er `"cap:"`
- `Store::put(seed, ttl_s~)`: Udfør `SET <prefix><hex_seed> 1 EX <ttl_s>` for at skrive det frø, der skal verificeres
- `Store::del(seed)`: Udfør `DEL <prefix><hex_seed>` for at forbruge frøet og returnere, om det fandtes. Eventuelle fejl i den underliggende overførsel eller protokol konverteres konsekvent til `StoreError`
