# hix/cookie

Восьмаки барномавии барои содир кардани Cookie-и дастгоҳи беҳолат (номи пешфарз `i`), навсозии худкори он ва гирифтани шиносномаи корбар ба таври асинхронӣ.

Ҳар як шиносномаи дастгоҳ аз 16 байт адади тасодуфии криптографӣ ва 3 байт рамзи шумораи рӯзҳои содиршуда ташкил ёфта, ба сатри 26-каратаи base64url рамзгузорӣ мешавад; ҳангоми дастрасии аввал Cookie-и дарозмуддати `HttpOnly` ба таври худкор фиристода мешавад, пас аз расидан ба фосилаи навсозӣ ба таври худкор нав карда мешавад ва ҳамзамон гирифтани ID-и нишасти корбар тибқи талабот бо боркунии суст дастгирӣ мешавад.

Агар барои ба таври худкор гирифтани домени сабтшавандаи eTLD+1 дар асоси рӯйхати пешхатҳои умумӣ ва мубодилаи Cookie байни зердоменҳо ниёз бошед, аз [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) истифода баред.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Восьмакиро танзим карда, дар функсияи коркарди RPC шиносномаи дастгоҳ ва корбарро гиред:

```moonbit
// Сохтани восьмак бо функсияи баргашти ҷустуҷӯи шиносномаи корбар
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Агар 0UL баргардад, корбар меҳмон аст; агар адади ғайрисифр бошад, ID-и корбари воридшударо нишон медиҳад
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Дар функсияи коркарди RPC тибқи талабот гиред (натиҷаҳо дар дохили як даста ба таври худкор кэш мешаванд)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Шарҳи интерфейсҳо

### Восьмак ва сиёсати домен

- `CookieI()`: восьмаки пешфарзи Cookie-и дастгоҳро месозад (номи `"i"`, танҳо барои домени ҷорӣ, навсозии пешфарз пас аз 12 рӯз)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: функсияи баргашти асинхронии таҳлили шиносномаи корбарро месозанд ва мепайванданд; варианти дуюм инчунин `@srv.Request`-ро қабул мекунад
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: номи Cookie, сиёсати домен, хусусияти `Secure` ва эътимод ба `X-Forwarded-Host`-ро танзим мекунанд
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: фосилаи навсозӣ ва манбаи соатро муайян мекунанд
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: барои намунаи мавҷуда таҳлилгари асинхронии шиносномаи корбарро муайян ё иваз мекунанд
- `CookieI::wrap(next)`: интерфейси `@srv.Layer`-ро амалӣ карда, шиносномаи дастгоҳ ва функсияи баргашти ҷустуҷӯро ба хусусиятҳои дархост ворид мекунад ва тибқи талабот `Set-Cookie`-ро менависад
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: сиёсатҳои `Domain`-и Host-Only, домени собит ё таҳлили фармоиширо муайян мекунанд

### Гирифтани шиноснома ва навъҳои додаҳо

- `extract_device(ctx)`: `DeviceId`-и дастаи ҷориро мегирад; агар восьмак пайваст нашуда бошад, шиносномаи нави муваққатӣ месозад
- `extract_guest_uid(ctx)`: функсияи баргашти танзимшударо барои гирифтани `GuestUid` (барои корбари вориднашуда `0`) иҷро мекунад ва кэши дохили дастаро бо `extract_uid` муштарак мекунад
- `extract_uid(ctx)`: `Uid`-и корбари воридшударо мегирад; агар натиҷаи ҷустуҷӯ `0` бошад, хатои ҳолати `NeedSignin`-ро меандозад
- `DeviceId`: функсияҳои `to_bytes()`, `to_base64()` (калиди роҳи 22-карата), `is_new()` ва `is_renewed()`-ро пешниҳод мекунад
- `Uid` / `GuestUid`: навъҳои муҳорибаи шиносномаи корбаранд; шиносномаи `UInt64`-ро тавассути `val()` мегиранд
- `CookieError`: хатои санҷиши танзимотро нишон медиҳад ва `BadDomain`, `BadName` ва `message()`-ро дар бар мегирад

### Ёрирасонҳои рамзгузорӣ ва доимӣ

- `b64url_encode(data)` / `b64url_decode(str)`: рамзгузорӣ ва рамзкушоии base64url бе пуркунанда
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: функсияҳои ёрирасон барои стандартизатсия ва санҷиши синтаксии домен
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: доимҳои номи пешфарзи Cookie, шумораи пешфарзи сонияҳои навсозӣ, шумораи байтҳои шиносномаи дастгоҳ ва ҳадди болоии муддати эътибор
