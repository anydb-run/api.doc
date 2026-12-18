# hix/captcha/vk

Backend d'emmagatzematge sense estat de llavors de captxa de clic basat en Redis / Valkey.

Implementa el tret `Store` de [captcha](https://github.com/anydb-run/api/tree/main/captcha), escriu les llavors hexadecimals dels reptes ja emesos en claus amb TTL a Valkey o Redis i, en la verificació, executa una eliminació atòmica per evitar la reproducció. Adecuat per a serveis de múltiples instàncies i desplegaments sense estat a Cloudflare Workers.

Per al middleware de captxa i l'empaquetatge del protocol de línia, vegeu [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); per al client de Valkey, vegeu [vk](https://github.com/anydb-run/api/tree/main/vk).

## Exemple d'ús

Incloeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Passeu qualsevol instància de client que implementi `@vk_client.Executor` per construir l'emmagatzematge i connectar-lo al servei de captxes:

```moonbit
// Construiu l'emmagatzematge amb el client de Valkey o el client Peer (el prefix de clau predeterminat és "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Descripció de la interfície

- `VkCaptchaStore(exec, prefix?)`: construeix un emmagatzematge de captxes basat en `@vk_client.Executor`; el prefix de clau predeterminat és `"cap:"`
- `Store::put(seed, ttl_s~)`: executa `SET <prefix><hex_seed> 1 EX <ttl_s>` per escriure la llavor pendent de verificació
- `Store::del(seed)`: executa `DEL <prefix><hex_seed>` per consumir la llavor i retornar si existia; qualsevol error de transmissió o de protocol a nivell inferior es converteix uniformement en `StoreError`
