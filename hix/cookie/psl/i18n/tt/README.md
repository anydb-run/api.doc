# hix/cookie/psl

Җәмәгать ахыры исемлеге нигезендә регистрланучы домен ачыклау һәм Cookie домен стратегиясен киңәйтү.

Эчке кагыйдәләр җыелмасы белән күп дәрәҗәле җәмәгать ахырларын аерып, портлар һәм югарсыз символларны тикшереп, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) өчен аерма-доменнар аша Cookie автоматик ирештерү өчен `CookieDomain` стратегиясе тәкъдим итү.

## Куллану мисалы

`moon.pkg` файлында кертү:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Соравның регистрланучы доменын автоматик аерып җиһаз Cookie ларын уртак итү:

```moonbit
// api.example.com.cn өчен Cookie Domain ны автоматик рәвештә example.com.cn итеп билгели
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Регистрланучы доменны аерым ачыклап тикшерү
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Интерфейс тасвирламасы

- `auto_tld()`: Сорав домены буенча динамик рәвештә регистрланучы домен eTLD+1 ны исәпләп `@cookie.CookieDomain` стратегиясен кайтара; бер тамга домен, IP яки чиста җәмәгать ахыры очраганда Host-Only га кире кайта
- `fixed(domain)`: Кертелгән кыйммәт законлы һәм җәмәгать ахыры булмаган регистрланучы домен икәнлеген тикшерә, узган очракта даими `@cookie.CookieDomain` төзи, әлгә кирәкмәгән очракта `@cookie.CookieError::BadDomain` ташлап җибәрә
- `registrable_domain(host)`: Нормальләштерелгән хост исеме (портны, ахыргы ноктаңы бетереп кечкенә хәрефләргә күчереп) eTLD+1 ын ачыклый; кертелгән кыйммәт IP, localhost, чиста җәмәгать ахыры яки синтаксис ягыннан дөрес булмаган булса `None` кайтара
