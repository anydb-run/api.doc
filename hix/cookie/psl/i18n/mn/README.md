# hix/cookie/psl

Нийтийн сулжээний жагсаалтад суурилсан бүртгэгдэх домен нэрийн тайлбар болон Cookie-ийн доменын бодлогын өргөтгөл.

Дотоод дүрмийн сангаар олон түвшний нийтийн сулжээг хасаж, порт болон хууль бус тэмдэгтийг шалгаж, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) төслийн дэд домэйнүүд хооронд Cookie-г автоматаар хуваалцах `CookieDomain` бодлогыг хангана.

## Хэрэглээний жишээ

`moon.pkg`-д оруулна:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Хүсэлтийн бүртгэгдэх домен нэрийг автоматаар гаргаж, төхөөрөмжийн Cookie-г хуваалцана:

```moonbit
// api.example.com.cn-ийн Cookie Domain-г автоматаар example.com.cn болгоно
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Бүртгэгдэх домен нэрийг тусад нь тайлбарлан шалгана
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Интерфейсийн тайлбар

- `auto_tld()`：Хүсэлтийн домен нэрийн дагуу динамик байдлаар тооцоолсон бүртгэгдэх домен eTLD+1-ийн `@cookie.CookieDomain` бодлогыг буцаана. Нэг хэсэгтэй домен, IP эсвэл цэвэр нийтийн сулжээ таарвал Host-Only горимд шилжинэ
- `fixed(domain)`：Оролт нь хууль ёсны бөгөөд нийтийн сулжээ биш бүртгэгдэх домен мөн эсэхийг шалгаж, шалгарахад тогтмол `@cookie.CookieDomain` бүтээж, эсрэг тохиолдолд `@cookie.CookieError::BadDomain` алдаа гаргана
- `registrable_domain(host)`：Стандарчилсан хост нэрийн (порт, эцсийн цэгийг арилгаж жижиг үсэгт шилжүүлсэн) харгалзах eTLD+1-ийг тайлбарлан буцаана. Оролт нь IP, localhost, цэвэр нийтийн сулжээ эсвэл синтакс алдаатай бол `None` буцаана
