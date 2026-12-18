# hix/cookie

Посредник без стања за издавање колачића уређаја (основни назив `i`), аутоматско продужење и асинхрону екстракцију корисничког идентитета.

Сваки идентификатор уређаја кодира се из 16 бајтова криптографске насумичности и 3 бајта броја дана важења у 26-карактерну base64url ниску; при првој посети аутоматски се издаје `HttpOnly` дуготрајни колачић, а по достизању интервала продужења аутоматски се врши лизгукајуће продужење, уз подршку лењег учитавања корисничког ID сесије по потреби.

Ако је потребно аутоматски издвојити региструјући домен eTLD+1 на основу јавне суфикс листе ради дељења колачића преко поддомена, комбинујте са [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Пример коришћења

Увези у `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Подесите посредника и екстрахујте идентитет уређаја и корисника у RPC функцији:

```moonbit
// Гради посредник са повратном функцијом за упит идентитета корисника
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Повратак 0UL означаје посетиоца, ненула вредност означаје ID пријављеног корисника
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Екстракција по потреби у RPC функцији (резултати у истој серији се аутоматски кешују)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Објашњење интерфејса

### Посредник и стратегија домена

- `CookieI()`: гради подразумевани посредник за колачић уређаја (назив `"i"`, само тренутни домен, основно продужење 12 дана)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: гради и повезује асинхрони повратни метод за резолуцију корисничког идентитета, други додатно прима `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: подешава назив колачића, стратегију домена, атрибут `Secure` и да ли се верује `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: поставља интервал продужења и извор сатнице
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: поставља или замењује асинхрони резолвер корисничког идентитета за постојећу инстанцу
- `CookieI::wrap(next)`: имплементира `@srv.Layer`, убацује идентификатор уређаја и повратну функцију за упит у атрибуте захтева и уписује `Set-Cookie` по потреби
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: дефинише `Domain` стратегију Host-Only, фиксног домена или прилагодљиве резолуције

### Екстракција идентитета и типови података

- `extract_device(ctx)`: екстрахује `DeviceId` тренутне серије; ако посредник није повезан, привремено генерише нови идентификатор
- `extract_guest_uid(ctx)`: позива постављену повратну функцију за упит ради екстракције `GuestUid` (за непријављене `0`) и дели кеш унутар серије са `extract_uid`
- `extract_uid(ctx)`: екстрахује `Uid` пријављеног корисника; ако упит врати `0`, баца `NeedSignin` стање грешке
- `DeviceId`: пружа `to_bytes()`, `to_base64()` (22-карактерни рутинг кључ), `is_new()` и `is_renewed()`
- `Uid` / `GuestUid`: омотачни типови корисничког идентитета, преко `val()` се добија `UInt64` идентификатор
- `CookieError`: грешка валидације конфигурације, укључује `BadDomain`, `BadName` и `message()`

### Кодирање и помоћне константе

- `b64url_encode(data)` / `b64url_decode(str)`: base64url кодирање/декодирање без пуњења
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: помоћне функције за нормализацију домена и синтактичку провјеру
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: константе за основни назив колачића, основни број секунди продужења, број бајтова идентификатора уређаја и горња граница важења
