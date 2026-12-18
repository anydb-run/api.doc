# hix/captcha/vk

Бястанны бэкэнд для захоўвання насення клікавых капч на аснове Redis / Valkey.

Рэалізуе характарыстыку `Store` з [captcha](https://github.com/anydb-run/api/tree/main/captcha): запісвае шаснаццацірыначнае насенне ўжо выдадзенага выкліку ў Valkey або Redis з ключом з TTL, а пры праверцы атамарна выдаляе яго для абароны ад паўторнага выкарыстання. Падыходзіць для шматэкземплярных сэрвісаў і бястанных разгортванняў у Cloudflare Workers.

Сярэдні модуль капчы і абгортка пратакола знаходзяцца ў [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), а кліент Valkey — у [vk](https://github.com/anydb-run/api/tree/main/vk).

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Перадайце любы экземпляр кліента, які рэалізуе `@vk_client.Executor`, для стварэння сховішча і падключэння да сэрвісу капчы:

```moonbit
// Стварыце сховішча з кліентам Valkey або Peer (пярэдняя частка ключа па змаўчанні — "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Апісанне інтэрфейсаў

- `VkCaptchaStore(exec, prefix?)`: стварае сховішча капчы на аснове `@vk_client.Executor`; пярэдняя частка ключа па змаўчанні — `"cap:"`
- `Store::put(seed, ttl_s~)`: выконвае `SET <prefix><hex_seed> 1 EX <ttl_s>`, запісваючы насенне для праверкі
- `Store::del(seed)`: выконвае `DEL <prefix><hex_seed>`, спажываючы насенне і вяртаючы звесткі пра яго наяўнасць; усе памылкі перадачы або пратакола на нізкім узроўні аднастайна пераўтвараюцца ў `StoreError`
