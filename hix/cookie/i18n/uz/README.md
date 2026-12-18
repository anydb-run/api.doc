# hix/cookie

Holatsiz qurilma Cookie (standart nom `i`) chiqarish, avtomatik yangilanish va asinxron foydalanuvchi identifikatsiyasini ajratib olish oʻrtacha dasturi.

Har bir qurilma identifikatori 16 baytli kriptografik tasodifiy son va 3 baytli chiqarish kunlari 26 belgoli base64url belgilar qatoriga kodlanadi; birinchi murojaatda avtomatik `HttpOnly` uzoq muddatli Cookie beriladi, yangilanish oraligʻiga yetganda avtomatik aylanma yangilanish amalga oshiriladi, shuningdek talab boʻyicha kechiktirilgan yuklash orqali foydalanuvchi sessiya ID ni qoʻllab-quvvatlaydi.

Agar ommaviy soʻnlovlar roʻyxati asosida qayd qilinadigan domen eTLD+1 ni avtomatik ajratib olib, pastdomenlar orqali Cookie ni almashlashtirish kerak boʻlsa, [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) dan foydalaning.

## Ishlatilish misoli

`moon.pkg` da kiritish:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Oʻrtacha dasturni sozlash va RPC ishlov berish funksiyasida qurilma hamda foydalanuvchi identifikatsiyasini ajratib olish:

```moonbit
// Foydalanuvchi identifikatsiyasi soʻrov qaytaruvchisi bilan oʻrtacha dastur qurilishi
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL qaytarilsa mehmon, noldan farqli boʻlsa kiritilgan foydalanuvchi ID ni bildiradi
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC ishlov berish funksiyasida talab boʻyicha ajratib olish (bir toʻplam ichida natijalar avtomatik keshlanadi)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Interfeys tavsifi

### Oʻrtacha dastur va domen siyosati

- `CookieI()`: Standart qurilma Cookie oʻrtacha dasturini qurish (nom `"i"`, faqat hozirgi domen, standart 12 kunlik yangilanish)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Asinxron foydalanuvchi identifikatsiyasi tahlil qaytaruvchisini qurish va ulash; ikkinchisi qoʻshimcha ravishda `@srv.Request` qabul qiladi
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie nomini, domen siyosatini, `Secure` xossasini va `X-Forwarded-Host` ga ishonishni sozlash
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Yangilanish oraligʻini va soat manbasini oʻrnatish
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Mavjud instans uchun asinxron foydalanuvchi identifikatsiyasi tahlilchisini oʻrnatish yoki almashtirish
- `CookieI::wrap(next)`: `@srv.Layer` ni amalga oshiradi, qurilma identifikatorini va soʻrov qaytaruvchisini soʻrov xossalariga kiritadi va talab boʻyicha `Set-Cookie` yozadi
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, aniq domen yoki maxsus tahlil asosidagi `Domain` siyosatini aniqlashtirish

### Identifikatsiya ajratib olish va maʼlumot turlari

- `extract_device(ctx)`: Joriy toʻplamni `DeviceId` ni ajratib oladi; oʻrtacha dastur ulanmagan boʻlsa vaqtincha yangi identifikator yaratiladi
- `extract_guest_uid(ctx)`: Sozlangan qaytaruvchidan orqali `GuestUid` ni ajratib oladi (kiritilmagan holatda `0`), `extract_uid` bilan toʻplam ichida keshni umumlashtiradi
- `extract_uid(ctx)`: Kiritilgan foydalanuvchining `Uid` ini ajratib oladi; soʻrov `0` qaytarsa `NeedSignin` holat xatoligi tashlanadi
- `DeviceId`: `to_bytes()`, `to_base64()` (22 belgili marshrut kaliti), `is_new()` va `is_renewed()` ni taqdim etadi
- `Uid` / `GuestUid`: Foydalanuvchi identifikatsiyasi oʻram turlari, `val()` orqali `UInt64` identifikator olinadi
- `CookieError`: Sozlash tekshiruv xatolari, `BadDomain`, `BadName` va `message()` ni oʻz ichiga oladi

### Kodlash va doimiy qiymatlar yordamchilari

- `b64url_encode(data)` / `b64url_decode(str)`: Toʻldirmasiz base64url kodlash va dekodlash
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Domen normallashtirish va sintaksis tekshiruv yordamchi funksiyalari
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie standart nomi, standart yangilanish soni (s), qurilma identifikatori bayt soni va amal qilish muddati yuqori chegarasi doimiy qiymatlari
