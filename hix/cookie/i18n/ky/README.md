# hix/cookie

Абалсыз түзмөк Cookie (дефолт аталышы `i`) чыгаруу, автоматтык узартуу жана асинхрондуу колдонуучу идентификациясын алуу ортоңку модулуну.

Ар бир түзмөк идентификатору 16 байт криптографиялык кокустук сан жана 3 байт чыгаруу мөөнөтүнүн кодунан түзүлгөн 26 белгиден турган base64url сабы болуп саналат. Биринчи кайрылууда `HttpOnly` касиетине ээ узак мөөнөттүү Cookie автоматтык түрдө берилет, узартуу аралыгына жеткенде автоматтык түрдө жаңыртылып турат, ошондой эле зарыл болгондо гана колдонуучунун сессия IDсин кечигип жүктөө колдоого алынат.

Жалпы суффикс тизмеси негизинде катталуучу домендердин eTLD+1 версияларын автоматтык алып, аркылуу домендер арасында Cookie бөлүшүү керек болсо, [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) менен бирге колдонуңуз.

## Колдонуу мисалы

`moon.pkg` файлына киргизиңиз:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Ортоңку модулдү конфигурациялап, RPC иштетүүчү функциясында түзмөк жана колдонуучу идентификациясын алыңыз:

```moonbit
// Колдонуучу идентификациясын издөө callback'и менен ортоңку модулдү түзүү
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL кайтарса — конок, нөлдөн айырмалуу маани болсо — кирген колдонуучунун IDси
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC иштетүүчү функциясында зарыл болгондо алуу (бир пакет ичиндеги натыйжалар автоматтык кэштелет)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Интерфейс жөнүндө маалымат

### Ортоңку модуль жана домен стратегиясы

- `CookieI()`: дефолттуу түзмөк Cookie ортоңку модулун түзөт (аталышы `"i"`, азыркы домен менен гана, дефолтуу узартуу мөөнөтү — 12 күн)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: асинхрондуу колдонуучу идентификациясын чечмелөө callback'ин түзүп байланыштырат; экинчиси мындан тышкары `@srv.Request` кабыл алат
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie аталышын, домен стратегиясын, `Secure` касиетин жана `X-Forwarded-Host` ишенимдүүбү же жокпу аныктайт
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: узартуу аралыгын жана убакыт булагын коёт
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: мурда түзүлгөн инстанска асинхрондуу колдонуучу идентификациясын чечмелөөчүнү коёт же алмаштырат
- `CookieI::wrap(next)`: `@srv.Layer` аткарат, айгіматтык танымал менен сурам кагылышын өтүнүү касиеттерине коюп, зарыл болгондо `Set-Cookie` жазат
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, туруктуу домен же өз ара чечүү `Domain` саясатын аныктайт

### Ата-мисал алуусу жана маалымат түрлөрү

- `extract_device(ctx)`: учурдагы партиянын `DeviceId`ин алат, аралык программалык кошулбаса вакайтуу жаңы танымал түзөт
- `extract_guest_uid(ctx)`: конфигурацияланган сурам кагылышын чакырып `GuestUid` алат (кирбесе `0`), `extract_uid` менен партия ичиндеги кэшти бөлүшөт
- `extract_uid(ctx)`: кирген колдонуучунун `Uid`ин алат, сурам `0` кайтарып жатса `NeedSignin` абал катасын чыгарат
- `DeviceId`: `to_bytes()`, `to_base64()` (22 символдук роутинг ачкыч), `is_new()` жана `is_renewed()` берет
- `Uid` / `GuestUid`: колдонуучу ата-мисал баштама түрлөрү, `val()` аркылуу `UInt64` танымал алынат
- `CookieError`: конфигурация текшерүү катасы, `BadDomain`, `BadName` жана `message()` камтыйт

### Коддоо жана туруктуулар жардамчысы

- `b64url_encode(data)` / `b64url_decode(str)`: толтуруусуз base64url коддоо/декоддоо
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: домен нормалдаштыруу жана синтаксистик текшерүү жардамчы функциялары
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie өңүлүк аты, өңүлүк жаңылоо секундасы, айгіматтык танымал байт саны жана жарамдуулук чек туруктуулары
