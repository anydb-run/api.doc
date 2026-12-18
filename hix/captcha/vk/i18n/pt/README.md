# hix/captcha/vk

Backend para armazenamento de sementes de CAPTCHA de clique sem estado, baseado em Redis / Valkey.

Implementa a característica `Store` do [captcha](https://github.com/anydb-run/api/tree/main/captcha), gravando sementes hexadecimais de desafios já emitidos em chaves com TTL no Valkey ou Redis. Durante a verificação, executa exclusão atômica para prevenir replay, sendo adequado para serviços com múltiplas instâncias e implantações sem estado no Cloudflare Workers.

Para o middleware de CAPTCHA e a encapsulação do protocolo de linha, consulte [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha). Para o cliente Valkey, consulte [vk](https://github.com/anydb-run/api/tree/main/vk).

## Exemplo de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Passe uma instância de cliente que implemente `@vk_client.Executor` para construir o armazenamento e integrá-lo ao serviço de CAPTCHA:

```moonbit
// Construa o armazenamento usando o cliente Valkey ou o cliente Peer (o prefixo padrão da chave é "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Descrição da interface

- `VkCaptchaStore(exec, prefix?)`: Constrói um armazenamento de CAPTCHA baseado em `@vk_client.Executor`, com o prefixo padrão da chave `"cap:"`
- `Store::put(seed, ttl_s~)`: Executa `SET <prefix><hex_seed> 1 EX <ttl_s>` para gravar a semente a ser verificada
- `Store::del(seed)`: Executa `DEL <prefix><hex_seed>` para consumir a semente e retornar se ela existia. Exceções de transmissão ou de protocolo subjacentes são uniformemente convertidas em `StoreError`
