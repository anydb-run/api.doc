# hix/cookie/psl

Разширение за разрешаване на регистрируеми домейни и стратегия за Cookie домейни на базата на списъка на общите суфикси.

На базата на вградена библиотека с правила отстранява многоуровнови общи суфикси и валидира портове и невалидни символи; предоставя `CookieDomain` стратегия за автоматично споделяне на Cookie между поддомейни за [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Примери за употреба

Въвеждане в `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Автоматично извличане на регистрируемия домейн на запитването и споделяне на Cookie на устройството:

```moonbit
// Автоматично задаване на Cookie Domain за api.example.com.cn към example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Отделно разрешаване и валидиране на регистрируемия домейн
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Описание на интерфейса

- `auto_tld()`: Връща `@cookie.CookieDomain` стратегия, която динамично изчислява регистрируемия домейн eTLD+1 според домейна на запитването; при среща с едичастен домейн, IP адрес или чист общ суфикс се прибяга до Host-Only
- `fixed(domain)`: Валидира дали входът е валиден регистрируем домейн, който не е общ суфикс; при успех създава фиксиран `@cookie.CookieDomain`, в противен случай хвърля `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Разрешава eTLD+1, съответстващ на нормализирания хост (отстранен порт, завършваща точка и преведено в малки букви); връща `None`, ако входът е IP адрес, localhost, чист общ суфикс или синтактично невалиден
