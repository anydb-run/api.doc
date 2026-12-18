# hix/cookie/psl

Таҳлили доменҳои сабтшаванда бар асоси рӯйхати суфиши умумӣ ва васеъ кардани сиёсати домени Cookie.

Бо истифода аз китобхонаи дохилии қоидаҳо суфиши умумии чандсатҳаро хориҷ карда, порт ва аломатҳои ғайриқонуниро санҷида, барои [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) сиёсати `CookieDomain`-ро таъмин мекунад, ки Cookie-ро байни зердоменҳо ба таври худкор мубодила мекунад.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Домени сабтшавандаи дархостро ба таври худкор ҷудо карда, Cookie-и дастгоҳро мубодила кунед:

```moonbit
// Ба таври худкор Cookie Domain-и api.example.com.cn-ро ба example.com.cn муайян мекунад
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Домени сабтшавандаро алоҳида таҳлил ва санҷиш мекунад
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Шарҳи интерфейсҳо

- `auto_tld()`：Сиёсати `@cookie.CookieDomain`-ро бармегардонад, ки eTLD+1-и домени сабтшавандаро мувофиқи домени дархост ба таври динамикӣ ҳисоб мекунад; дар мавриди домени яктегӣ, IP ё суфши умумии холис ба реҷаи Host-Only мегузарад
- `fixed(domain)`：Санҷиш мекунад, ки вуруди додашуда домени сабтшавандаи қонуни ғайрисуфши умумӣ мебошад ё не; агар тасдиқ шавад, `@cookie.CookieDomain`-и собит месозад, вагарна хатои `@cookie.CookieError::BadDomain`-ро меандозад
- `registrable_domain(host)`：eTLD+1-ро барои номи стандартизатсияшудаи мизбон (бо хориҷ кардани порт, нуқтаи охир ва табдил додан ба ҳарфҳои хурд) таҳлил мекунад; агар вуруд IP, localhost, суфши умумии холис ё дорои синтакси ғайриқонунӣ бошад, `None`-ро бармегардонад
