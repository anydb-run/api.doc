# hix/cookie

Хәлсез җайланма кукиен (баштагы исеме `i`) бирү, автоматик яңарту һәм асинхрон кулланучы шәхесен алу уртачыл программасы.

Һәр җайланма идентификаторы 16 байт криптографик очраклы санны һәм 3 байт бирелү көннәрен 26 символлы base64url юлсына кодлый; беренче керүдә `HttpOnly` билгеле озын вакытлы куки автоматик рәвештә бирелә, яңарту аралыгы тулгач ул автоматик яңартыла, шул ук вакытта ихтыяҗ буенча соңыннан йөкләүчән кулланучы сессиясе идентификаторын да тәкъдим итә.

Иҗтимагый суффикслар исемлегенә (PSL) нигезләнеп теркәлә торган домен eTLD+1-не автоматик алып, асдоменнар аша кукины уртаклау өчен [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) модулен кулланыгыз.

## Куллану мисалы

`moon.pkg` файлына кертү:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Уртачыл программаны көйләп, RPC эшкәртү функциясендә җайланма һәм кулланучы шәхесен алу:

```moonbit
// Кулланучы шәхесен эзләү кире элемтәсе белән уртачыл программаны төзү
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL кайтару — кунак; нульдән аерым сан — кергән кулланучы идентификаторы
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC эшкәртү функциясендә ихтыяҗ буенча алу (бер пакет эчендә нәтиҗәләр автоматик кэшлая)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Интерфейс аңлатмасы

### Уртачыл программа һәм домен стратегиясе

- `CookieI()`: җайланма кукиесе өчен уртачыл программаны баштагы көйләүләр белән төзи (исеме `"i"`, бары тик хәзерге домен, яңарту — 12 көн)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: кулланучы шәхесен асинхрон ачучы кире элемтәне төзи һәм тоташтыра; соңгысы өстәмә рәвештә `@srv.Request` кабул итә
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: куки исемен, домен стратегиясен, `Secure` атрибутын һәм `X-Forwarded-Host`-ны ышанычлы дип санармы-юкмы икәнен көйләү
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: яңарту аралыгын һәм вакыт чыганагын билгеләү
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: гамәлдәге инстанска кулланучы шәхесен асинхрон ачучыны билгеләү яки алыштыру
- `CookieI::wrap(next)`: `@srv.Layer` интерфейсын тормышка ашыра, җайланма идентификаторын һәм эзләү кире элемтәсен сорау үзлекләренә кертә,
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`：Host-Only, билгеләнгән домен яки үзгәртмәле аңлату өчен `Domain` стратегиясен билгеләү

### Шәхесне аерып алу һәм мәгълүмат төрләре

- `extract_device(ctx)`：хәзерге пакетның `DeviceId`-ын аерып ала; арадаш программа тоташтырылмаган булса, вакытлыча яңа идентификатор булдыра
- `extract_guest_uid(ctx)`：конфигурацияләнгән эзләү кире элемтәсен чакырып `GuestUid`-ны аерып ала (кермәгән булса — `0`), `extract_uid` белән пакет эчендәге кэшны уртак куллана
- `extract_uid(ctx)`：кергән кулланучының `Uid`-ын аерып ала; эзләү нәтиҗәсе `0` булса, `NeedSignin` халәт хатасын ташлый
- `DeviceId`：`to_bytes()`, `to_base64()` (22 билгеле маршрут ачкычы), `is_new()` һәм `is_renewed()` ысулларын тәкъдим итә
- `Uid` / `GuestUid`：кулланучы шәхесен уратып торган төрләр; `val()` аша `UInt64` идентификаторын алырга мөмкин
- `CookieError`：конфигурацияне тикшерү хатасы; `BadDomain`, `BadName` һәм `message()`-ны үз эченә ала

### Кодлау һәм константалар өчен ярдәмчелләр

- `b64url_encode(data)` / `b64url_decode(str)`：тулыландырусыз base64url кодлау һәм декодлау
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：доменны стандартлаштыру һәм синтаксисны тикшерү ярдәмче функцияләре
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookie-ның стандарт исеме, яңартуның стандарт вакыты (секундларда), җайланма идентификаторының байт саны һәм гамәлдәлек вакытының максималь чиге константалары
