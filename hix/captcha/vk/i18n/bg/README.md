# hix/captcha/vk

Безсъстоятелно хранилище за семена на капча за кликвания, базирано на Redis / Valkey.

Реализира характеристиката `Store` на [captcha](https://github.com/anydb-run/api/tree/main/captcha), като записва шестнадесетичните семена на вече издадени предизвикателства в Valkey или Redis с ключове с TTL и при проверка извършва атомарно изтриване за предотвратяване на повторна употреба; подходящо за услуги с множество инстанци и безсъостоянно внедряване с Cloudflare Workers.

За междинния софтуер за капча и опаковането на линейния протокол вижте [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), а за клиента на Valkey — [vk](https://github.com/anydb-run/api/tree/main/vk).

## Пример за употреба

Внесете в `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Предайте произволен клиентски екземпляр, реализиращ `@vk_client.Executor`, за да създадете хранилището и да го свържете със службата за капча:

```moonbit
// Създайте хранилище с клиент на Valkey или Peer (по подразбиране префиксът на ключа е "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Описание на интерфейса

- `VkCaptchaStore(exec, prefix?)`: Създава хранилище за капча, базирано на `@vk_client.Executor`, с дефалтен префикс на ключа `"cap:"`
- `Store::put(seed, ttl_s~)`: Изпълнява `SET <prefix><hex_seed> 1 EX <ttl_s>`, за да запише семето за проверка
- `Store::del(seed)`: Изпълнява `DEL <prefix><hex_seed>`, за да изчерпи семето и връща дали то е съществувало; грешки при преноса или протокола на ниско ниво се преобразуват в `StoreError`
