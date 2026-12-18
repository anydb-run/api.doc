# demo/app

Олон платформ руу зориулсан бүрэн стекийн жишээ аппликейшний гол маршрутын угсрах багц; Native болон Cloudflare Workers орчинд ажиллах боломжтой.

Кодын үүсгэгчээр гаргасан `/todo` болон `/probe` RPC үйлчилгээ, эрүүл мэндийн шалгах `/health` төгсгөл, товшилтын баталгаажуулагч, төхөөрөмжийн Cookie, хүсэлтийн биеийн хязгаарлалт, CORS, жинхэнэ IP-ийн задлан болон холбооны логын интерсепторыг нэгтгэнэ.

Жишээ интерфэйсийн тодорхойлолтыг [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) болон [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) хуудсуудаас, үүсгэсэн кодыг [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) хуудсаас үзнэ үү.

## Хэрэглээний жишээ

`moon.pkg`-д оруулна уу:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Маршрутын үйлчилгээг бүтээж эзэмшигч HTTP серверт холбоно уу:

```moonbit
// Баталгаажуулагчийн мэдээллийг санах ойд хадгалах анхдагч аргыг ашиглан үйлчилгээний экземпляр бүтээх
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Эсвэл баталгаажуулагчийн хадгалах талбарыг өөрөөр тодорхойлно (жишээлбэл @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Эрүүл мэндийн шалгалт, баталгаажуулагч, пакетан RPC, урсгал түлхэлт болон илрүүлэх интерфэйсийг шалгахын тулд бүх талын нэгдсэн тестийг ажиллуулна уу:

```bash
moon test demo/app
```

## Интерфэйсийн тайлбар

- `DEFAULT_BODY_LIMIT`: Хүсэлтийн биеийн анхдагч хэмжээний дээд хязгаар, 1 MiB-ээр тогтмол тодорхойлогдсон
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Баталгаажуулагчийн мэдээллийг санах ойд хадгалах аргыг ашиглан бүрэн `@srv.Service` бүтээх; зөв урттай давхарга өгөгдөөгүй бол санамсаргүйгээр үүсгэнэ.
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store`-ийг хэрэгжүүлсэн аливаа хадгалах талбарыг ашиглан маршрутын үйлчилгээ бүтээж, эрүүл мэндийн шалгалт, үүсгэсэн RPC маршрутууд болон `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` интерсепторуудыг дараалан холбоно.
- `reset_demo_state()`: Жишээний санах ой дахь хийх ажлын хадгалах төлөвийг дахин тохируулах (тестийн тусгаарлалтад зориулсан)
