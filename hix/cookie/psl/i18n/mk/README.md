# hix/cookie/psl

Резолвирање на регистрирачки домени и проширување на Cookie доменска политика, базирано на Јавна суфиксна листа.

Базирано на вградена база правила, отстранува повеќениво јавни суфикси и валидира порта и невалидни карактери, обезбедувајќи `CookieDomain` политика за автоматско споделување на Cookie меѓу поддомени за [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Пример за користење

Доведување во `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Автоматско издвојување на регистрирачки домени од запросот и споделување на cookie на уредот:

```moonbit
// Автоматски поставување на Cookie Domain за api.example.com.cn на example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Поединечно резолвирање и валидација на регистрирачки домени
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Опис на интерфејси

- `auto_tld()`: Враќа `@cookie.CookieDomain` политика што динамички го пресметува регистрирачкиот домени eTLD+1 според доменот на запросот; при сингл-етикетен домени, IP или чист јавен суфикс, се враќа Host-Only
- `fixed(domain)`: Валидира дали влезот е валиден регистрирачки домени што не е јавен суфикс; при успех гради фиксиран `@cookie.CookieDomain`, во спротивно фрла `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Резолвира eTLD+1 за нормализирано хосто име (отстранува порт, крајна точка и го претворува во мали букви); ако влезот е IP, localhost, чист јавен суфикс или синтактички невалиден, враќа `None`
