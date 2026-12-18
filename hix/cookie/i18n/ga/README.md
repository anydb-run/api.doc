# hix/cookie

Meánbhogearra do chuisníní gléas gan staid (ainm réamhshocraithe `i`) a sheoladh, athnuachan uathoibríoch agus tarraingt neamhshioncronach aitheantais úsáideora.

Códúitear gach sainaithní gléas mar shreang base64url 26 charachtar ó 16 bheart suaimhneas criptéagraifigh agus 3 bhéart láithreacha seolta; nuair a rochtanaar é den chéad uair, seoltar cuisnín fadtéarmach `HttpOnly` go huathoibríoch, agus nuair a bhíonn an tréimhse athnuachana tarraithe, athnuathraítear é go huathoibríoch, agus tacaítear freisin le lódáil leathain de réir mar is gá d'IOS seisiúin an úsáideora.

Má theastaíonn uait eTLD+1, is é sin an t-ainm fearainn in-chláraithe, a tharraingt go huathoibríoch bunaithe ar liosta poiblí sufixí chun cuisníní a roinnt thar fho-fhearainn, comhcheanglaigh [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Sampla úsáide

Tabhair isteach i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Socraigh an meánbhogearra agus tarraing sainaithní an ghléis agus aitheantas an úsáideora amach sa fheidhm láimhseála RPC:

```moonbit
// Tóg meánbhogearra le callaback chun aitheantas úsáideora a chuardach
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Má thugtar 0UL ar ais, is cuairteoir é; má thugtar luach neamh-nialasach ar ais, is é sin UID an úsáideora logáilte isteach
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Tarraing amach de réir mar is gá sa fheidhm láimhseála RPC (stóráiltear na torthaí go huathoibríoch sa taisce don bhaisc chéanna)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Sonraíocht an gcomhéadain

### Meánbhogearra agus beartas an fhearainn

- `CookieI()`: Tóg meánbhogearra cuisnín gléas réamhshocraithe (ainm `"i"`, don fhearann reatha amháin, athnuachan réamhshocraithe tar éis 12 lá)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Tóg agus nasc callaback neamhshioncronach parsála aitheantais úsáideora; glacann an dara ceann `@srv.Request` mar thoscuireadh breise
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Socraigh ainm an chuisnín, beartas an fhearainn, an airí `Secure` agus an gá a mheas `X-Forwarded-Host` mar iontaofa
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Socraigh tréimhse an athnuachana agus foinse na clog
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Socraigh nó athsholáisigh an t-ionscóir neamhshioncronach parsála aitheantais úsáideora le haghaidh sampla atá ann cheana
- `CookieI::wrap(next)`: Cur `@srv.Layer` i bhfeidhm, insill sainaithní an ghléis agus an callaback cuardaigh isteach i ngnéithe an iarratais, agus scríobh `Set-Cookie` de réir mar is gá
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Sainigh beartas `Domain` mar Host-Only, fearann seasta, nó parsáil shaincheaptha

### Tarraingt aitheantais agus cineálacha sonraí

- `extract_device(ctx)`: Tarraing `DeviceId` an bhaisc reatha amach; mura bhfuil an meánbhogearra nasctha, cruthaigh sainaithní nua go sealadach
- `extract_guest_uid(ctx)`: Glaoigh ar an callaback cuardaigh socraithe chun `GuestUid` a tharraingt amach (is `0` é mura bhfuil logáilte isteach), agus roinneann sé an t-uisce don bhaisc le `extract_uid`
- `extract_uid(ctx)`: Tarraing `Uid` an úsáideora logáilte isteach amach; má thugann an cuardach `0` ar ais, scaoil botún stádais `NeedSignin`
- `DeviceId`: Soláthraíonn sé `to_bytes()`, `to_base64()` (eochair rúitire 22 carachtar), `is_new()` agus `is_renewed()`
- `Uid` / `GuestUid`: Cineálacha pacáistithe aitheantais úsáideora; faigh an t-ainmniú `UInt64` trí `val()`
- `CookieError`: Botún bailíochtaithe socraithe, lena n-áirítear `BadDomain`, `BadName` agus `message()`

### Códú agus cúnamh tairiseach

- `b64url_encode(data)` / `b64url_decode(str)`: Códú agus déchódú base64url gan líontán
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Feidhmeanna cúnta chun fearainn a chaighdeánú agus a bhailíocht sintiúnach a sheiceáil
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Tairisigh don ainm cuisnín réamhshocraithe, don tréimhse athnuachana réamhshocraithe in soicindí, do líon bearta sainaithní an ghléis agus don uasteorainn tréimhse bailíochta
