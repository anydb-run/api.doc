# hix/captcha/vk

Backend de stockage sans état des graines de CAPTCHA par clic basé sur Redis / Valkey.

Implémente la caractéristique `Store` de [captcha](https://github.com/anydb-run/api/tree/main/captcha) : écrit les graines hexadécimales des défis émis dans Valkey ou Redis sous forme de clés avec TTL, et effectue une suppression atomique lors de la vérification pour prévenir le rejeu ; adapté aux services multi-instances et aux déploiements sans état sur Cloudflare Workers.

Le middleware CAPTCHA et l'encapsulation du protocole filaire sont disponibles dans [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) ; le client Valkey se trouve dans [vk](https://github.com/anydb-run/api/tree/main/vk).

## Exemple d'utilisation

Importez dans `moon.pkg` :

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Passez une instance de client implémentant `@vk_client.Executor` pour construire le stockage et l'intégrer au service CAPTCHA :

```moonbit
// Construire le stockage avec un client Valkey ou un client Peer (préfixe de clé par défaut : "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Description de l'interface

- `VkCaptchaStore(exec, prefix?)` : construit un stockage CAPTCHA basé sur `@vk_client.Executor`, avec un préfixe de clé par défaut de `"cap:"`
- `Store::put(seed, ttl_s~)` : exécute `SET <prefix><hex_seed> 1 EX <ttl_s>` pour écrire la graine à vérifier
- `Store::del(seed)` : exécute `DEL <prefix><hex_seed>` pour consommer la graine et renvoyer sa présence ; toute anomalie de transport ou de protocole sous-jacente est uniformément convertie en `StoreError`
