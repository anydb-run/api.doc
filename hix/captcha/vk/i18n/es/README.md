# hix/captcha/vk

Backend sin estado para el almacenamiento de semillas de CAPTCHA de clic basado en Redis / Valkey.

Implementa el rasgo `Store` de [captcha](https://github.com/anydb-run/api/tree/main/captcha), escribiendo las semillas en hexadecimal de los desafíos emitidos en Valkey o Redis como claves con TTL y ejecutando una eliminación atómica en la verificación para prevenir reproducciones; apto para servicios multiproceso y despliegues sin estado en Cloudflare Workers.

Para el middleware de CAPTCHA y el encapsulado del protocolo en línea, consulte [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); para el cliente de Valkey, consulte [vk](https://github.com/anydb-run/api/tree/main/vk).

## Ejemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Pase una instancia de cliente que implemente `@vk_client.Executor` para construir el almacenamiento e integrarlo con el servicio de CAPTCHA:

```moonbit
// Construya el almacenamiento con el cliente Valkey o el cliente Peer (prefijo de clave predeterminado: "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Descripción de la interfaz

- `VkCaptchaStore(exec, prefix?)`: Construye un almacenamiento de CAPTCHA basado en `@vk_client.Executor`, con prefijo de clave predeterminado `"cap:"`
- `Store::put(seed, ttl_s~)`: Ejecuta `SET <prefix><hex_seed> 1 EX <ttl_s>` para escribir la semilla pendiente de verificación
- `Store::del(seed)`: Ejecuta `DEL <prefix><hex_seed>` para consumir la semilla y devolver si existía; las excepciones de transporte o protocolo subyacentes se convierten uniformemente en `StoreError`
