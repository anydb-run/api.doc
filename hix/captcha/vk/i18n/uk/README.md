# hix/captcha/vk

Безстановий бекенд зберігання сідів клік-капчі на базі Redis / Valkey.

Реалізує рису `Store` з [captcha](https://github.com/anydb-run/api/tree/main/captcha), записує шістнадцяткові сіди виданих челенджів у Valkey або Redis як ключі з TTL і під час перевірки виконує атомарне видалення для запобігання повторному відтворенню; підходить для багатоекземплярних сервісів і безстанового розгортання Cloudflare Workers.

Проміжне ПЗ для captcha та обгортка дротового протоколу — у [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), клієнт Valkey — у [vk](https://github.com/anydb-run/api/tree/main/vk).

## Приклад використання

Імпортуйте у `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Передайте будь-який екземпляр клієнта, що реалізує `@vk_client.Executor`, щоб побудувати сховище й під'єднати його до сервісу captcha:

```moonbit
// Побудувати сховище з використанням клієнта Valkey або клієнта Peer (типовий префікс ключа — "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Опис інтерфейсу

- `VkCaptchaStore(exec, prefix?)`: створює сховище captcha на основі `@vk_client.Executor`, типовий префікс ключа — `"cap:"`
- `Store::put(seed, ttl_s~)`: виконує `SET <prefix><hex_seed> 1 EX <ttl_s>`, записуючи сід, що очікує перевірки
- `Store::del(seed)`: виконує `DEL <prefix><hex_seed>`, споживає сід і повертає, чи він існував; винятки базового транспорту або протоколу уніфіковано перетворюються на `StoreError`
