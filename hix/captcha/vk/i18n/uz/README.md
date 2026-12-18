# hix/captcha/vk

Redis / Valkey asosidagi holatsiz bosish tasdiqlash kodi urug‘larini saqlash backendi.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) ning `Store` xususiyatini amalga oshiradi: chiqarilgan sinovlarning o‘n oltilik urug‘larini TTL’li kalit sifatida Valkey yoki Redis’ga yozadi, tekshiruv paytida esa qayta o‘ynatishning oldini olish uchun ularni atomik ravishda o‘chiradi. Ko‘p instansli xizmatlar va Cloudflare Workers’dagi holatsiz joylashtirishlar uchun mos.

Tasdiqlash kosi vositachisi va chiziqli protokolni qadoqlash [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) da, Valkey mijoz esa [vk](https://github.com/anydb-run/api/tree/main/vk) da ko‘rsatilgan.

## Ishlatish misoli

`moon.pkg` ichiga kiritish:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` ni amalga oshiruvchi istalgan mijoz instansini uzatib, saqlashni tuzish va uni tasdiqlash kosi xizmatiga ulash:

```moonbit
// Valkey mijozidan yoki Peer mijozidan foydalanib saqlashni tuzish (kalitning standart prefiksi "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Interfeys tavsifi

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` asosida tasdiqlash kosi saqlashini tuzadi, kalitning standart prefiksi — `"cap:"`
- `Store::put(seed, ttl_s~)`: tekshirilishi kerak bo‘lgan urug‘ni `SET <prefix><hex_seed> 1 EX <ttl_s>` orqali yozadi
- `Store::del(seed)`: `DEL <prefix><hex_seed>` orqali urug‘ni iste’mol qiladi va uning mavjudligini qaytaradi; quyi darajadagi uzatish yoki protokol xatolari bir tekis `StoreError` ga aylantiriladi
