# hix/captcha/vk

Zustandsloses Backend zur Speicherung von Click-Captcha-Samen auf Basis von Redis / Valkey.

Implementiert das `Store`-Trait von [captcha](https://github.com/anydb-run/api/tree/main/captcha), speichert die hexadezimale Samenkennung bereits ausgestellter Herausforderungen als TTL-Schlüssel in Valkey oder Redis und führt bei der Verifizierung eine atomare Löschung zur Verhinderung von Replay-Angriffen durch. Geeignet für Multi-Instance-Dienste und zustandslose Bereitstellungen mit Cloudflare Workers.

Siehe [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) für das Captcha-Middleware- und Wire-Protocol-Wrapper sowie [vk](https://github.com/anydb-run/api/tree/main/vk) für den Valkey-Client.

## Anwendungsbeispiel

In `moon.pkg` einbinden:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Eine beliebige Client-Instanz, die `@vk_client.Executor` implementiert, übergeben, um den Speicher zu konstruieren und an den Captcha-Dienst anzubinden:

```moonbit
// Speicher mit Valkey-Client oder Peer-Client aufbauen (Standard-Schlüsselpräfix: "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Schnittstellenbeschreibung

- `VkCaptchaStore(exec, prefix?)`: Konstruiert einen Captcha-Speicher auf Basis von `@vk_client.Executor`, Standard-Schlüsselpräfix: `"cap:"`
- `Store::put(seed, ttl_s~)`: Führt `SET <prefix><hex_seed> 1 EX <ttl_s>` aus, um die zu verifizierende Samenkennung zu schreiben
- `Store::del(seed)`: Führt `DEL <prefix><hex_seed>` aus, um die Samenkennung zu verbrauchen und zurückzugeben, ob sie existierte; alle zugrunde liegenden Übertragungs- oder Protokollfehler werden einheitlich in `StoreError` umgewandelt
