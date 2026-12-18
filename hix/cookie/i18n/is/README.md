# hix/cookie

Ástandsfrjálsur tækja-Cookie (sjálfgefið nafn `i`) útgáfa, sjálfvirk endurnýjun og ósamhliða útdráttur notendaauðkennis.

Hvert tækjaauðkenni er kóðað úr 16 bætum af dularfræðilegum slembitölum og 3 bætum sem tákna útgáfudaga, og gefið út sem 26 stafa base64url-streng. Við fyrstu heimsókn er sjálfkrafa send `HttpOnly` langvirk Cookie; þegar endurnýjunartími er kominn er hún sjálfkrafa endurnýjuð, auk þess sem unnt er að sóa notendasessauðkenni aðeins þegar þess er þörf.

Ef þú þarft að draga sjálfkrafa fram skráningarhæft lén (eTLD+1) byggt á lista yfir almenna lénareiti til að deila Cookie milli undirléna, skaltu nota [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Notkunardæmi

Innleiððu í `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Stilltu millihugbúnaðinn og drægtu út tækja- og notendaauðkenni í RPC-vinnslufalli:

```moonbit
// Smíðaðu millihugbúnað með afturkalli fyrir leit að notendaauðkenni
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL merkir gest, annað merkir auðkenni skráðs notanda
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Drægtu út aðeins þegar þess er þörf í RPC-vinnslufalli (niðurstöður eru sjálfkrafa geymdar í skammti)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Umskiptalýsing

### Millihugbúnaður og lénastefna

- `CookieI()`: Smíðar sjálfgefna tækja-Cookie-millihugbúnað (nafn `"i"`, aðeins núverandi lén, sjálfgefin 12 daga endurnýjun)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Smíðar og festir ósamhliða afturkall fyrir greiningu notendaauðkennis; hið síðarnefnda tekur einnig við `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Stillar nafn Cookie, lénastefnu, `Secure`-eiginleika og hvort treysta skuli `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Stillar endurnýjunartíma og upptöku á tíma
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Stillar eða skiptir út ósamhliða notendaauðkennisgreinara fyrir núverandi innsæti
- `CookieI::wrap(next)`: Innleiðir `@srv.Layer`, setur tækjaauðkenni og leitarafturkall í beiðnieiginleika og skrifar `Set-Cookie` þegar þess er þörf
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Skilgreinir `Domain`-stefnu sem er Host-Only, föst lén eða sérsniðin greining

### Auðkenning og gagnategundir

- `extract_device(ctx)`: Drægt út `DeviceId` fyrir núverandi skammt; ef millihugbúnaður er ekki festur er nýtt auðkenni búið til tímabundið
- `extract_guest_uid(ctx)`: Kallar á stillt leitarafturkall til að draga út `GuestUid` (`0` ef engin innskráning) og deilir skammtageymslu með `extract_uid`
- `extract_uid(ctx)`: Drægt út `Uid` skráðs notanda; ef leit skilar `0` er `NeedSignin`-stöðuvilla kastað
- `DeviceId`: Veitir `to_bytes()`, `to_base64()` (22 stafa leiðaralykil), `is_new()` og `is_renewed()`
- `Uid` / `GuestUid`: Umbúðartegundir fyrir notendaauðkenni; fáðu `UInt64`-gildi með `val()`
- `CookieError`: Villur vegna ógildra stillinga, þar á meðal `BadDomain`, `BadName` og `message()`

### Hjálparföll fyrir kóðun og fasta

- `b64url_encode(data)` / `b64url_decode(str)`: Base64url-kóðun og -afkóðun án fyllingartákna
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Hjálparföll fyrir staðlað lén og málfræðilega sannprófun
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Fastar fyrir sjálfgefið Cookie-nafn, sjálfgefin endurnýjunartími í sekúndum, fjöldi bíta í tækjaauðkenni og hámarks gildistími
