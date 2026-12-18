# hix/captcha/vk

Stateless opslagbackend voor click-captcha-seeds, gebaseerd op Redis / Valkey.

Implementeert het `Store`-kenmerk van [captcha](https://github.com/anydb-run/api/tree/main/captcha), schrijft de hexadecimale seeds van uitgegeven uitdagingen met TTL-sleutels naar Valkey of Redis en voert bij verificatie een atomele verwijdering uit om herhalingen te voorkomen. Geschikt voor services met meerdere instanties en stateless implementaties met Cloudflare Workers.

Zie [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) voor de captcha-middleware en de line-protocol-encapsulatie, en [vk](https://github.com/anydb-run/api/tree/main/vk) voor de Valkey-client.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Geef een client-instantie die `@vk_client.Executor` implementeert mee om de opslag te construeren en aan te sluiten op de captcha-service:

```moonbit
// Construeer de opslag met een Valkey-client of Peer-client (standaard sleutelprefix: "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Interfacebeschrijving

- `VkCaptchaStore(exec, prefix?)`: construeert een captcha-opslag gebaseerd op `@vk_client.Executor`, met als standaard sleutelprefix `"cap:"`
- `Store::put(seed, ttl_s~)`: voert `SET <prefix><hex_seed> 1 EX <ttl_s>` uit om de te verifiëren seed te schrijven
- `Store::del(seed)`: voert `DEL <prefix><hex_seed>` uit om de seed te verbruiken en retourneert of deze bestond; alle onderliggende transmissie- of protocolfouten worden omgezet in `StoreError`
