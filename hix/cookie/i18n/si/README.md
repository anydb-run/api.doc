# hix/cookie

අවස්ථාව රහිත උපකරණ Cookie (මූලික නාමය `i`) නිකුත් කිරීම, ස්වයංක්‍රීය අලුත් කිරීම් සහ අසමහිත පරිශීලක අනන්‍යතාව නිවැර්දි කිරීම මැද්දේකාරීය.

උපකරණ නිරූපණය බවින් එකක් 16 බයිට් මූලික ආරක්ෂිත අහඹු අංක සහ 3 බයිට් නිකුත් දින 26 අකුරු base64url දාමයක් ලෙස කෝඩ් කෙරේ. ප්‍රථම ප්‍රවේශයේදී දීර්ඝ කාලීන `HttpOnly` Cookie එකක් ස්වයංක්‍රීයව නිකුත් කෙරේ. අලුත් කිරීමේ අන්තරයට හැරුණු පසු ස්වයංක්‍රීයව අලුත් කෙරේ, එමඟින් පරිශීලක සෙසන් ID අවශ්‍ය විට විලම්බිතව පූරණය කිරීමට ද සමර්ථවේ.

පොදු පසුබින ලිපියනය මූලික කොන්දේසියෙන් eTLD+1 ලියාපදිංචි කළ හැකි භූමිය ස්වයංක්‍රීයව නිවැර්දි කර උප භූමිය හරහා Cookie බෙදාහැරීමට අවශ්‍ය නම්, [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) සමඟ භාවිතා කරන්න.

## භාවිතා උදාහරණය

`moon.pkg` හි ආනයනය කිරීම:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

මැද්දේකාරීය සැකසුම සහ RPC ප්‍රතික්‍රියා ශ්‍රිතයෙන් උපකරණ හා පරිශීලක අනන්‍යතාවය නිවැර්දි කිරීම:

```moonbit
// පරිශීලක අනන්‍යතාවය විමසුම් ආපසු ක්‍රියාවලිය සහිත මැද්දේකාරීය ගොඩනැගීම
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ආපසු හැරවීම ඉතිරි වන්නන් නිරූපණය කරයි, ශුන්‍ය නොවන අගය ලියාපදිංචි පරිශීලක ID නිරූපණය කරයි
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC ප්‍රතික්‍රියා ශ්‍රිතයේ අවශ්‍ය විට නිවැර්දි කිරීම (එකම කණ්ඩායම තුළ ප්‍රතිඵල ස්වයංක්‍රීයව අංශු කෙරේ)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ඉන්ටර්ෆේස් විස්තර

### මැද්දේකාරීය හා භූමිය ක්‍රමවේදය

- `CookieI()`: මූලික උපකරණ Cookie මැද්දේකාරීය ගොඩනැගීම (නාමය `"i"`, වර්තමාන භූමිය පමණක්, මූලිකව දින 12 අලුත් කිරීම)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: අසමහිත පරිශීලක අනන්‍යතාවය විග්‍රහ ආපසු ක්‍රියාවලිය ගොඩනැගීම සහ සම්බන්ධ කිරීම, පසුවන් අමතරව `@srv.Request` ලබා ගනී
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie නාමය, භූමිය ක්‍රමවේදය, `Secure` ගුණාංගය සහ `X-Forwarded-Host` ආශ්වාදිත දැනීම සැකසුම
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: අලුත් කිරීමේ අන්තරය හා කාල මූලය සැකසුම
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: පවතින උදාහරණයක් සඳහා අසමහිත පරිශීලක අනන්‍යතාවය විග්‍රහකය සැකසුම හෝ ආදේශ කිරීම
- `CookieI::wrap(next)`: `@srv.Layer` ක්‍රියාත්මක කිරීම, උපකරණ නිරූපණය සහ විමසුම් ආපසු ක්‍රියාවලිය ඉල්ලුම් ගුණාංගවලට ආපදන කිරීම සහ අවශ්‍ය විට `Set-Cookie` වලට ලියවීම
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, නියත භූමිය හෝ අභිකර්මාණුක විග්‍රහයේ `Domain` ක්‍රමවේදය නිර්වචනය කිරීම

### අනන්‍යතාව නිවැර්දි කිරීම හා දත්ත වර්ග

- `extract_device(ctx)`: වර්තමාන කණ්ඩායමේ `DeviceId` නිවැර්දි කිරීම, මැද්දේකාරීය සම්බන්ධ නොවේ නම් අතරමැදි නව නිරූපණයක් ජනනය කිරීම
- `extract_guest_uid(ctx)`: සැකසුම් කළ විමසුම් ආපසු ක්‍රියාවලිය ක්‍රියාත්මක කර `GuestUid` නිවැර්දි කිරීම (ලියාපදිංචි නොවේ නම් `0`), `extract_uid` සමඟ කණ්ඩායම තුළ අංශු බෙදාහැරීම
- `extract_uid(ctx)`: ලියාපදිංචි පරිශීලකයාගේ `Uid` නිවැර්දි කිරීම, විමසුම `0` ආපසු හැරවේ නම් `NeedSignin` ස්ථිති දෝෂයක් උසස් කිරීම
- `DeviceId`: `to_bytes()`, `to_base64()` (22 අකුරු මාර්ගය යතුර), `is_new()` සහ `is_renewed()` සපයයි
- `Uid` / `GuestUid`: පරිශීලක අනන්‍යතාවය වෘත්තීය වර්ගය, `val()` ඔස්සේ `UInt64` නිරූපණය ලබා ගනී
- `CookieError`: සැකසුම් පරීක්ෂා දෝෂය, `BadDomain`, `BadName` සහ `message()` අඩංගු

### කෝඩිං සහ නියතය උපායම

- `b64url_encode(data)` / `b64url_decode(str)`: පිරවුම රහිත base64url කෝඩිං/ඩිකෝඩිං
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: භූමිය ඉහළවර්ගීකරණය හා ව්‍යාකරණ පරීක්ෂාව සඳහා උපාය ශ්‍රිත
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie මූලික නාමය, මූලික අලුත් කිරීමේ තත්පර ගණන, උපකරණ නිරූපණ බයිට් ගණන සහ වලංගු කාල සීමාව නියතය
