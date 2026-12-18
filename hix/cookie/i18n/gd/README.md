# hix/cookie

Miotagair airson foillseachadh, ath-nuadhachadh fèin-ghluasadach, is toirt a-mach aithne chleachdaiche as-in-àmhainn air coigear stàite-luath (ainm stèidh-chumanta `i`).

Tha gach aithne-chomharra coigear air a ghoirleachadh bho 16 bhiot de shuimhearachd chript-eòlasach is 3 bhiot de làithean foillseachaidh gu stèar base64url le 26 caractar. Nuair a thuitear a-steach a' charson, thèid coigear `HttpOnly` fada-mhìle a chur an comhair gu fèin-ghluasadach; nuair a ruigeas e an t-eadar-ama ath-nuadhachaidh, thèid ath-nuadhachadh sgòlaidh fèin-ghluasadach, is 'sa tha comas slighe-lusaid ID seisein a' cheachdaiche air a bheil feum aig ùine.

Ma tha feum agad air an dàimh chlàraichte eTLD+1 a thogail gu fèin-ghluasadach stèidhichte air an Liosta Phuiblicheach nan Post-èifeachdan gus coigear a roinn thar fo-dhaimhean, cleachd [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Eiseimpleir cleachdaidh

A' toirt a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Cuir an miotagair an cruth is tog aithne an coigear is aithne a' cheachdaiche ann am fuacthaichean làimhseachaidh RPC:

```moonbit
// Tog miotagair le put-baill airson sgrùdadh aithne cheachdaiche
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Thairg 0UL airson neach-tùise, neo-neoni airson ID chleachdaiche a chur air loga a-steach
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Tog air a bheil feum ann am fuacthaichean làimhseachaidh RPC (tha toraidhean air an stòradh gu fèin-ghluasadach taobh a-staigh an aon bhuaid)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Mìneachadh eadar-aghaidh

### Miotagair is poileasaidh dàimh

- `CookieI()`: Tog miotagair coigear stèidh-chumanta (ainm `"i"`, an dàimh an-dràsta a-mhàin, ath-nuadhachadh 12 latha stèidh-chumanta)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Tog is ceangal put-baill seòlaidh aithne cheachdaiche as-in-àmhainn; ghabh an darna fear `@srv.Request` a bharr
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cuir an ainm coigear, poileasaidh dàimh, feart `Secure`, is an eil `X-Forwarded-Host` air a theagmsachadh
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Suidhich eadar-ama ath-nuadhachaidh is tùs an uairear
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Suidhich no cuir an àite seòlaidhear aithne cheachdaiche as-in-àmhainn air eisimpleir a tha ann mu thràth
- `CookieI::wrap(next)`: Dèan `@srv.Layer`, cuir aithne an coigear is put-baill sgrùdadh a-steach ri feartan an iarraidh is sgrìobh `Set-Cookie` nuair a bheir feum
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Mìnich poileasaidh `Domain` Host-A-mhàin, dàimh stèidhichte, no seòladh gnàthach

### Toirt a-mach aithne is seòrsaichean dàta

- `extract_device(ctx)`: Tog `DeviceId` an t-seata an-dràsta; mura b' e miotagair air a cheangal, gin aithne ùr gluasaid
- `extract_guest_uid(ctx)`: Gairm an put-baill sgrùdadh air a chuir an cruth gus `GuestUid` a thogail (gun loga a-steach: `0`), is roinn còst stòrais taobh a-staigh a' bhuid ainne ris `extract_uid`
- `extract_uid(ctx)`: Tog `Uid` a' cheachdaiche a chur air loga a-steach; ma thilleas an sgrùdadh `0`, tog fàilligeadh staid `NeedSignin`
- `DeviceId`: Thar `to_bytes()`, `to_base64()` (euchd riathraidh 22 charactar), `is_new()` is `is_renewed()`
- `Uid` / `GuestUid`: Seòrsaichean cearcall aithne cheachdaiche; gheibhear an t-euchd `UInt64` tro `val()`
- `CookieError`: Fàilligeadh dearbhaidh suidheachaidh, a' toirt a-steach `BadDomain`, `BadName` is `message()`

### Co-dhèanta is cuideachadairean seasmhach

- `b64url_encode(data)` / `b64url_decode(str)`: Co-dhèanta is foillseachadh base64url gun lìonadh
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Fuacthaichean cuideachaidh airson àbhaisteachd làimhseachaidh is dearbhaidh cainnt a' dhàimh
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Seasmhaichean ainm stèidh-chumanta a' choigear, secanan ath-nuadhachaidh stèidh-chumanta, àireamh bhiot de na h-aithnichean coigear is àrd-ìon na h-ùine-dhealbhaidh
