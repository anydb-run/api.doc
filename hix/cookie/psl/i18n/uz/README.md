# hix/cookie/psl

Umumiy siflar ro'yxatiga asoslangan ro'yxatdan o'tkaziladigan domenlarni tahlil qilish va Cookie domen siyosati kengaytmasi.

Integratsiya qilingan qoidalar bazasiga asoslanib ko'p darajali umumiy siflarni ajratib oladi, portlarni va noqonuniy belgilarni tekshiradi hamda [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) uchun sub-domenlar orqali Cookie larni avtomatik ulashishni taqdim etuvchi `CookieDomain` siyosatini shakllantiradi.

## Ishlatish namunasi

`moon.pkg` da import qilish:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

So'rovdagi ro'yxatdan o'tkaziladigan domenni avtomatik ajratib olish va qurilma Cookie larini ulashish:

```moonbit
// api.example.com.cn uchun Cookie domeni avtomatik ravishda example.com.cn etib belgilanadi
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Ro'yxatdan o'tkaziladigan domenni alohida tahlil qilish va tekshirish
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Interfeys tavsifi

- `auto_tld()`: So'rov domeni asosida ro'yxatdan o'tkaziladigan domenni (eTLD+1) dinamik hisoblaydigan `@cookie.CookieDomain` siyosatini qaytaradi; yagona nomli domen, IP yoki sof umumiy sifga duch kelganda Host-Only ga qaytadi
- `fixed(domain)`: Kiritilgan qiymat qonuniy va umumiy sif bo'lmagan ro'yxatdan o'tkaziladigan domen ekanligini tekshiradi; mos kelsa statik `@cookie.CookieDomain` ni shakllantiradi, aks holda `@cookie.CookieError::BadDomain` ni tashlaydi
- `registrable_domain(host)`: Normallashtirilgan xost nomi (port va oxirgi nuqta olib tashlangan, kichik harflarga o'tkazilgan) uchun mos eTLD+1 ni tahlil qiladi; kiritilgan qiymat IP, localhost, sof umumiy sif yoki sintaktik jihatdan noqonuniy bo'lsa `None` qaytaradi
