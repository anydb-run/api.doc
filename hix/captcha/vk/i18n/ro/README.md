# hix/captcha/vk

Backend de stocare fără stare pentru semințele codurilor de verificare prin clic, bazat pe Redis / Valkey.

Implementează trăsătura `Store` din [captcha](https://github.com/anydb-run/api/tree/main/captcha), scriind semințele hexazecimale ale provocărilor emise ca chei cu TTL în Valkey sau Redis și executând o ștergere atomică la verificare pentru a preveni retransmiterea; este potrivit pentru servicii multiinstanță și implementări fără stare pe Cloudflare Workers.

Consultați [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) pentru middleware-ul codurilor de verificare și încapsularea protocoalelor, iar pentru clientul Valkey, consultați [vk](https://github.com/anydb-run/api/tree/main/vk).

## Exemplu de utilizare

Importați în `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Pasați o instanță de client care implementează `@vk_client.Executor` pentru a construi stocarea și a o conecta la serviciul de coduri de verificare:

```moonbit
// Construiește stocarea folosind clientul Valkey sau clientul Peer (prefixul implicit al cheii este "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Descrierea interfeței

- `VkCaptchaStore(exec, prefix?)`: Construiește o stocare pentru coduri de verificare bazată pe `@vk_client.Executor`, cu prefixul implicit al cheii `"cap:"`
- `Store::put(seed, ttl_s~)`: Execută `SET <prefix><hex_seed> 1 EX <ttl_s>` pentru a scrie semința ce urmează a fi verificată
- `Store::del(seed)`: Execută `DEL <prefix><hex_seed>` pentru a consuma semința și returnează dacă aceasta exista; orice excepție de transmisie sau de protocol de la nivel inferior este convertită uniform în `StoreError`
