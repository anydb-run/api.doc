# hix/captcha/vk

Бессостоятельный бэкенд хранения семян для кликабельной капчи на основе Redis / Valkey.

Реализует трейт `Store` из [captcha](https://github.com/anydb-run/api/tree/main/captcha), записывая шестнадцатеричные семена выданных вызовов в Valkey или Redis с ключами, имеющими TTL, и выполняя атомарное удаление при проверке для предотвращения повторного использования. Подходит для многоэкземплярных сервисов и бессостояственных развертываний Cloudflare Workers.

Посредник капчи и обёртка линейного протокола — см. [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), клиент Valkey — см. [vk](https://github.com/anydb-run/api/tree/main/vk).

## Пример использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Передайте экземпляр любого клиента, реализующего `@vk_client.Executor`, чтобы создать хранилище и подключить сервис капчи:

```moonbit
// Создайте хранилище с помощью клиента Valkey или клиента Peer (префикс ключа по умолчанию — "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Описание интерфейса

- `VkCaptchaStore(exec, prefix?)`: создаёт хранилище капчи на основе `@vk_client.Executor`, префикс ключа по умолчанию — `"cap:"`
- `Store::put(seed, ttl_s~)`: выполняет `SET <prefix><hex_seed> 1 EX <ttl_s>` для записи семени, ожидающего проверки
- `Store::del(seed)`: выполняет `DEL <prefix><hex_seed>`, удаляет семя и возвращает, существовало ли оно; все ошибки передачи или протокола на нижнем уровне преобразуются в `StoreError`
