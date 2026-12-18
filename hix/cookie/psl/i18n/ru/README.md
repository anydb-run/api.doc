# hix/cookie/psl

Расширение для определения регистрируемых доменов по списку публичных суффиксов и настройки политики доменов Cookie.

На основе встроенной базы правил отключает многоуровневые публичные суффиксы и проверяет порты и недопустимые символы; предоставляет стратегию `CookieDomain` для автоматического распространения Cookie между поддоменами в [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Пример использования

Импорт в `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Автоматическое извлечение регистрируемого домена запроса и распространение Cookie устройства:

```moonbit
// Автоматически устанавливает Cookie Domain для api.example.com.cn как example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Отдельный разбор и проверка регистрируемого домена
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Описание интерфейса

- `auto_tld()`: возвращает стратегию `@cookie.CookieDomain`, вычисляющую регистрируемый домен eTLD+1 по домену запроса; при одноуровневом домене, IP-адресе или чисто публичном суффиксе переходит в режим Host-Only
- `fixed(domain)`: проверяет, является ли входное значение легитимным регистрируемым доменом (не публичный суффикс); при успехе формирует фиксированную `@cookie.CookieDomain`, иначе бросает исключение `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: определяет eTLD+1 для нормализованного имени узла (с удалением порта, точки в конце и приведением к нижнему регистру); если входное значение — IP-адрес, localhost, чисто публичный суффикс или синтаксически некорректное, возвращает `None`
