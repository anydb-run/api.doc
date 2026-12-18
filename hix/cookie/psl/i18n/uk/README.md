# hix/cookie/psl

Розшиження для визначення реєструваного домену та політики домену Cookie на основі списку суфісів.

На основі вбудованої бази правил видаляються багаторівневі суфікси, перевіряються порти та недозволені символи, що забезпечує політику `CookieDomain` для автоматичного спільного використання Cookie між піддоменами в [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Приклад використання

Імпорт у `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Автоматичне визначення реєструваного домену запиту та спільне використання Cookie пристрою:

```moonbit
// Автоматично встановлює домен Cookie для api.example.com.cn як example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Самостійне визначення та перевірка реєструваного домену
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Опис інтерфейсу

- `auto_tld()`: повертає політику `@cookie.CookieDomain`, що динамічно обчислює реєструваний домен eTLD+1 на основі домену запиту; при одноелементному домені, IP-адресі чи суфіксі повертає Host-Only
- `fixed(domain)`: перевіряє, чи є вхідні дані коректним реєструваним доменом, який не є суфіксом; після успішної перевірки формує фіксовану `@cookie.CookieDomain`, інакше викидає `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: визначає eTLD+1 для нормалізованого ім'я вузла (прибрано порт, завершальну крапку, перетворено в нижній регістр); якщо вхідні дані — IP-адреса, localhost, суфікс або синтаксично некоректні, повертає `None`
