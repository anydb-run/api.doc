# hix/captcha/vk

Backend sen estado para almacenar sementes de captchas de clic baseado en Redis / Valkey.

Implementa a característica `Store` de [captcha](https://github.com/anydb-run/api/tree/main/captcha), escribindo as sementes hexadecimais dos desafíos xa emitidos en Valkey ou Redis como claves con TTL e realizando unha eliminación atómica na verificación para evitar reproducións; axeitado para servizos con múltiples instancias e implementacións sen estado en Cloudflare Workers.

Para o middleware de captchas e a encapsulación do protocolo de liña, consulte [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); para o cliente de Valkey, consulte [vk](https://github.com/anydb-run/api/tree/main/vk).

## Exemplo de uso

Engada o seguinte en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Pase unha instancia de calquera cliente que implemente `@vk_client.Executor` para construír o almacenamento e conectalo ao servizo de captchas:

```moonbit
// Constrúa o almacenamento co cliente de Valkey ou co cliente Peer (o prefixo de clave predeterminado é "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Descrición da interface

- `VkCaptchaStore(exec, prefix?)`: constrúe un almacenamento de captchas baseado en `@vk_client.Executor`, cun prefixo de clave predeterminado de `"cap:"`
- `Store::put(seed, ttl_s~)`: executa `SET <prefix><hex_seed> 1 EX <ttl_s>` para escribir a semente pendente de verificación
- `Store::del(seed)`: executa `DEL <prefix><hex_seed>` para consumir a semente e devolver se existía; calquera erro de transmisión ou de protocolo subxacente convértese uniformemente en `StoreError`
