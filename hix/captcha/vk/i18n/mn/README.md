# hix/captcha/vk

Redis / Valkey дээр суурилсан төлөвгүй товшилтын баталгааны кодны үр хадгалах бэкенд.

[captcha](https://github.com/anydb-run/api/tree/main/captcha)-ийн `Store` шинж чанарыг хэрэгжүүлж, гаргасан сорилтын арван зургаан тоон үрийг TTL-тэй түлхүүр болгон Valkey эсвэл Redis-д бичнэ, баталгаажуулах үед атомар устгал гүйцэтгэж дахин тоглуулахаас сэргийлнэ. Олон инстанцтай үйлчилгээ болон Cloudflare Workers-ийн төлөвгүй байршуулалтад тохиромжтой.

Баталгааны кодын дундын программ хангамж болон шугаман протоколын багцлалтыг [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)-аас, Valkey клиентийг [vk](https://github.com/anydb-run/api/tree/main/vk)-аас үзнэ үү.

## Хэрэглээний жишээ

`moon.pkg`-д оруулна уу:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor`-ийг хэрэгжүүлсэн дурын клиентийн инстанцыг дамжуулж хадгалалтыг байгуулж, баталгааны кодын үйлчилгээтэй холбоно уу:

```moonbit
// Valkey клиент эсвэл Peer клиент ашиглан хадгалалт байгуулна (стандарт түлхүүрийн урд нэр нь "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Интерфейсийн тайлбар

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` дээр суурилсан баталгааны кодын хадгалалтыг байгуулна, стандарт түлхүүрийн урд нэр нь `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>`-ийг гүйцэтгэж баталгаажуулахыг хүлээж буй үрийг бичнэ
- `Store::del(seed)`: `DEL <prefix><hex_seed>`-ийг гүйцэтгэж үрийг ашиглан дуусгавар болгож, оршин байсан эсэхийг буцаана. Доод түвшний дамжуулалт эсвэл протоколын алдааг нэгэн адил `StoreError` болгон хувиргана
