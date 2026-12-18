# hix/captcha/vk

Backend pa-state për ruajtjen e farave të CAPTCHA-së së klikimeve, i bazuar në Redis / Valkey.

Implementon veçorinë `Store` të [captcha](https://github.com/anydb-run/api/tree/main/captcha), duke shkruar farën heksadecimalë të sfidave të lëshuara në Valkey ose Redis me një çelës me TTL; gjatë verifikimit kryen fshirje atomike për të parandaluar përsëritjen. Është i përshtatshëm për shërbime me shumë instanca dhe depërtim pa-state në Cloudflare Workers.

Për middleware-n e CAPTCHA-së dhe paketimin e protokollit të linjës, shihni [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); për klientin Valkey, shihni [vk](https://github.com/anydb-run/api/tree/main/vk).

## Shembull përdorimi

Importoni në `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Përcjellni një instancë klienti që implementon `@vk_client.Executor` për të krijuar ruajtjen dhe për ta integruar me shërbimin e CAPTCHA-së:

```moonbit
// Krijoni ruajtjen duke përdorur klientin Valkey ose klientin Peer (parapëlqimi i çelësit është "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Përshkrimi i ndërfaqes

- `VkCaptchaStore(exec, prefix?)`: Krijon një ruajtje CAPTCHA-je të bazuar në `@vk_client.Executor`; parapëlqimi i çelësit është `"cap:"`
- `Store::put(seed, ttl_s~)`: Ekzekuton `SET <prefix><hex_seed> 1 EX <ttl_s>` për të shkruar farën që duhet verifikuar
- `Store::del(seed)`: Ekzekuton `DEL <prefix><hex_seed>` për të konsumuar farën dhe kthen nëse ekzistonte; çdo gabim në transmetimin ose protokollin e shtresës së poshtme shndërrohet në mënyrë të unifikuar në `StoreError`
