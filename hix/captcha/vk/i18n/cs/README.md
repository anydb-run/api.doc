# hix/captcha/vk

Bezstavový backend pro ukládání semínek klikacích captcha založený na Redisu / Valkey.

Implementuje rozhraní `Store` z [captcha](https://github.com/anydb-run/api/tree/main/captcha), ukládá hexadecimální semínka již vydaných výzev do Valkey nebo Redisu jako klíče s TTL a při ověřování provádí atomické odstranění pro ochranu proti opakování. Vhodné pro služby s více instancemi i bezstavové nasazení v Cloudflare Workers.

Middleware pro captcha a obal pro linkový protokol najdete v [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), klienta Valkey pak v [vk](https://github.com/anydb-run/api/tree/main/vk).

## Příklad použití

V `moon.pkg` přidejte:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Pro vytvoření úložiště a připojení ke službě captcha předávejte instanci klienta implementujícího `@vk_client.Executor`:

```moonbit
// Vytvořte úložiště pomocí klienta Valkey nebo Peer (výchozí prefix klíče je "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Popis rozhraní

- `VkCaptchaStore(exec, prefix?)`: Vytvoří úložiště captcha založené na `@vk_client.Executor`. Výchozí prefix klíče je `"cap:"`
- `Store::put(seed, ttl_s~)`: Provede příkaz `SET <prefix><hex_seed> 1 EX <ttl_s>` a zapíše semínko čekající na ověření
- `Store::del(seed)`: Provede příkaz `DEL <prefix><hex_seed>`, spotřebuje semínko a vrátí, zda existovalo. Veškeré chyby přenosu nebo protokolu na nižší úrovni se převádějí na `StoreError`
