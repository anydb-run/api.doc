# hix/cookie/psl

Пашырэнне разбору рэгістрацыянальных даменаў на аснове спісу агульных суфіксаў і стратэгіі даменаў Cookie.

Выдаляе шматузроўневыя агульныя суфіксы на аснове ўбудаванай базы правілаў, праверяе порты і нелегальныя сімвалы, забяспечваючы для [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) стратэгію `CookieDomain` з аўтаматычным абагаваннем Cookie паміж паддаменамі.

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Аўтаматычна выдзяляе рэгістрацыянальны дамен запиту і абагульвае Cookie прылады:

```moonbit
// Аўтаматычна ўсталёўвае Cookie Domain для api.example.com.cn як example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Асобна аналізуе і правервае рэгістрацыянальны дамен
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Апісанне інтэрфейсаў

- `auto_tld()`: вяртае стратэгію `@cookie.CookieDomain` з дынамічна разлічаным паводле дамену запиту рэгістрацыянальным даменам eTLD+1; пры аднаўзроўневым дамене, IP-адрасе або чыстым агульным суфіксе пераходзіць на Host-Only
- `fixed(domain)`: правервае, ці з'яўляецца ўведзены дамен легальным рэгістрацыянальным даменам, які не з'яўляецца агульным суфіксам; пасля поспеху стварае фіксаваную `@cookie.CookieDomain`, інакш выкідвае `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: разбірае eTLD+1 для кананіфікаванага імя хоста (без парты, канцавой кропкі і з пераводам у ніжні рэгістр); калі ўведзены дамен з'яўляецца IP-адрасам, localhost, чыстым агульным суфіксам або мае нелегальны сінтаксіс, вяртае `None`
