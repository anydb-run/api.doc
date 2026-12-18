# hix/cookie

Үйр бүргэлгүй төхөөрөмжийн Cookie (түвшний нэр `i`) гаргах, автоматаар сунгах болон асинхрон хэрэглэгчийн нөхцөл илэрхийлэх дунд залга.

Түхүүн төхөөрөмжийн ID нь 16 байтын криптографийн санамсаргүй тоо болон 3 байтын гаргалт хоногийг 26 тэмдэгтийн base64url мөр болгон кодолдог бөгөөд эхний зочлолд автоматаар `HttpOnly` урт хугацааны Cookie гаргана, сунгах завсар хүртэл автоматаар налуугаар сунгах, мөн шаардлагаар удаан ачаалал хэрэглэгчийн session ID-г дэмждэг.

Нийтлэг сугаагын жагсаалтад тулгуурлан бүртгэлт дом eTLD+1-ийг автоматаар илэрхийлж дором дом хооронд Cookie-г хуваана гэвэл [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl)-ийг хамт хэрэглэнэ үү.

## Хэрэглээний жишээ

`moon.pkg`-д оруулах:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Дунд залгыг тохиргож RPC хянах функцэд төхөөрөмж болон хэрэглэгчийн нөхцөл илэрхийлэх:

```moonbit
// Хэрэглэгчийн нөхцөл хайх callback бүхий дунд залгыг бүтээх
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL буцаах нь зочин, тэг биш нь нэвтэрсэн хэрэглэгчийн ID гэсэн үг
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC хянах функцэд шаардлагаар илэрхийлэх (нэг бичлэг дотор үр дүн автоматаар кэшилэнэ)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Интерфейсийн тайлбар

### Дунд залга болон дом бодлого

- `CookieI()`: Түвшний төхөөрөмжийн Cookie дунд залгыг бүтээх (нэр `"i"`, зөвхөн одоогийн дом, түвшин 12 хоног сунгах)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Асинхрон хэрэглэгчийн нөхцөл тайлах callback-г бүтээж залгах, хоёр дахь нь нэмэлтээр `@srv.Request` хүлээн авна
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie-ийн нэр, дом бодлого, `Secure` шинж чанар болон `X-Forwarded-Host` итгэх/итгэхгүй тохиргох
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Сунгах завсар болон цагийн эх авлаг тохируулах
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Одоогийн инстансод асинхрон хэрэглэгчийн нөхцөл тайлагчийг тохируулах эсвэл солих
- `CookieI::wrap(next)`: `@srv.Layer`-ийг хэрэгжүүлэх, төхөөрөмжийн ID болон хайх callback-г хүсэлтийн шинж чанарт оруулж шаардлагатай үед `Set-Cookie`-д бичих
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, тогтмол дом эсвэл хувийн тайлбарын `Domain` бодлогыг тодорхойлох

### Нөхцөл илэрхийлэх ба өгөгдлийн төрөл

- `extract_device(ctx)`: Одоогийн бичлэгийн `DeviceId`-ийг илэрхийлэх, дунд залга залгаагүй бол түр хугацааны шинэ ID үүсгэнэ
- `extract_guest_uid(ctx)`: Тохиргосан хайх callback-ийг дуудаж `GuestUid` илэрхийлэх (нэвтэрээгүй бол `0`), `extract_uid`-тэй бичлэг доторх кэшийг хуваана
- `extract_uid(ctx)`: Нэвтэрсэн хэрэглэгчийн `Uid` илэрхийлэх, хайлт `0` буцаавал `NeedSignin` төвийн алдаа гаргана
- `DeviceId`: `to_bytes()`, `to_base64()` (22 тэмдэгтийн маршрут түлхүүр), `is_new()`, `is_renewed()`-ийг дэвшүүлнэ
- `Uid` / `GuestUid`: Хэрэглэгчийн нөхцөл багасгын төрөл, `val()`-ээр `UInt64` ID авна
- `CookieError`: Тохиргооны шалгалтын алдаа, `BadDomain`, `BadName` болон `message()` агуулна

### Кодлол болон тогтмол туслах

- `b64url_encode(data)` / `b64url_decode(str)`: Дүрслэлгүй base64url кодлол/декодлол
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Дом нормализаци болон синтаксис шалгах туслах функцүүд
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie-ийн түвшний нэр, түвшний сунгах секунд, төхөөрөмжийн ID-ийн бит хэмжээ болон хүчинтэй хугацааны дээд хязгаарын тогтмолууд
