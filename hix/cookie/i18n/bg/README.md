# hix/cookie

Междинен елемент за издаване на безсъстоятелни устройствени Cookie (по подразбиране име `i`), автоматично подновяване и асинхронно извличане на потребителска идентичност.

Всеки уредов идентификатор се кодира като низ от 26 символа base64url от 16-байтни криптографски случайни числа и 3-байтен брой дни за издаване; при първо посещаване се издава автоматично `HttpOnly` Cookie с дълъг срок, след достигане на интервала за подновяване се извършва автоматично ролещо подновяване, поддържа се и лениво зареждане на ID на потребителската сесия по изискване.

Ако е необходимо автоматично извличане на регистрируем домейн eTLD+1 въз основа на списъка с общи суфикси за споделяне на Cookie между поддомейни, използвайте [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Примери за употреба

Импорт в `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Конфигурирайте междинния елемент и извличайте уредовата и потребителската идентичност в RPC обработъчна функция:

```moonbit
// Изграждане на междинен елемент с обратен извик за справка на потребителска идентичност
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Връщане на 0UL означава гост, ненулева стойност – ID на влязъл потребител
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Извличане по изискване в RPC обработъчна функция (резултатите в същата партия се кэшират автоматично)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Описание на интерфейса

### Междинен елемент и домейн политика

- `CookieI()`: изграждане на потребителски междинен елемент за устройствени Cookie (име `"i"`, само текущ домейн, подновяване по подразбиране 12 дни)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: изграждане и монтиране на асинхронен обратен извик за решаване на потребителска идентичност; вторият допълнително приема `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: конфигуриране на име на Cookie, домейн политика, `Secure` атрибут и дали се вярва на `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: задава интервал за обновяване и източник на часовник
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: задава или заменя асинхронен решавач на потребителска идентичност върху съществуваща инстанция
- `CookieI::wrap(next)`: реализира `@srv.Layer`, инжектира устройствен идентификатор и обратно извикване за запитване в свойствата на заявката и записва `Set-Cookie` при нужда
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: дефинира стратегия `Domain` за Host-Only, фиксиран домейн или персонализирано разрешаване

### Извличане на идентичност и типове данни

- `extract_device(ctx)`: извлича `DeviceId` на текущата партида; ако междупрограмата не е монтирана, генерира нов идентификатор временно
- `extract_guest_uid(ctx)`: извиква конфигурираното обратно извикване за запитване, за да извлече `GuestUid` (за незалогнато е `0`), и споделя кеш в рамките на партидата с `extract_uid`
- `extract_uid(ctx)`: извлича `Uid` на залогнатия потребител; ако запитването върне `0`, хвърля грешка за състояние `NeedSignin`
- `DeviceId`: осигурява `to_bytes()`, `to_base64()` (22-символен ключ за маршрутизация), `is_new()` и `is_renewed()`
- `Uid` / `GuestUid`: опаковъчни типове за потребителска идентичност, чрез `val()` се получава идентификатор `UInt64`
- `CookieError`: грешка при валидиране на конфигурация, съдържа `BadDomain`, `BadName` и `message()`

### Кодироване и помощни константи

- `b64url_encode(data)` / `b64url_decode(str)`: base64url кодироване/декодироване без подравняване
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: помощни функции за нормализация и синтактична валидация на домейн
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: константи за подразбирано име на Cookie, подразбиращи се секунди за обновяване, брой байтове на устройствения идентификатор и горна граница на валидност
