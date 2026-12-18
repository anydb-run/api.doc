# hix/captcha/vk

Backend per l'archiviazione stateless di seed per CAPTCHA di clic, basato su Redis / Valkey.

Implementa la caratteristica `Store` di [captcha](https://github.com/anydb-run/api/tree/main/captcha), scrivendo in Valkey o Redis i seed esadecimali delle challenge già emesse come chiavi con TTL e, durante la verifica, eseguendo una cancellazione atomica per prevenire il replay. Adatto a servizi multi-istanza e a distribuzioni stateless su Cloudflare Workers.

Per il middleware dei CAPTCHA e l'incapsulamento del protocollo lineare, consultare [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); per il client Valkey, consultare [vk](https://github.com/anydb-run/api/tree/main/vk).

## Esempio di utilizzo

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Passare un'istanza di client che implementi `@vk_client.Executor` per costruire lo storage e integrarlo nel servizio CAPTCHA:

```moonbit
// Costruire lo storage utilizzando un client Valkey o Peer (prefisso predefinito delle chiavi: "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Descrizione delle interfacce

- `VkCaptchaStore(exec, prefix?)`: costruisce uno storage per CAPTCHA basato su `@vk_client.Executor`, prefisso predefinito delle chiavi: `"cap:"`
- `Store::put(seed, ttl_s~)`: esegue `SET <prefix><hex_seed> 1 EX <ttl_s>` per scrivere il seed in attesa di verifica
- `Store::del(seed)`: esegue `DEL <prefix><hex_seed>` per consumare il seed e restituisce un indicatore di presenza; eventuali errori di trasporto o di protocollo a livello inferiore vengono convertiti uniformemente in `StoreError`
