# hix/cookie

સ્ટેટલેસ ડિવાઇસ કૂકી (ડિફૉલ્ટ નામ `i`) એટરનસ, ઓટો-રિન્યુઅલ અને એસિન્ક્રોનસ યુઝર ઓળખ એક્સ્ટ્રેક્શન મિડલવેર.

દરેક ડિવાઇસ ઓળખ 16 બાઈટ ક્રિપ્ટોગ્રાફિક રેન્ડમનેસ અને 3 બાઈટ ઇશ્યુ દિવસોથી 26 અક્ષરોની base64url સ્ટ્રિંગ તરીકે એન્કોડ થાય છે; પ્રથમ વિઝિટ પર આપમેળે `HttpOnly` લોંગ-લિવ્ડ કૂકી સેટ થાય છે, રિન્યુઅલ ઈન્ટરવલ પૂરું થતાં આપમેળે રોલિંગ રિન્યુઅલ થાય છે, અને જરૂર મુજબ યુઝર સેશન ID લેઈ ઓળખે છે.

જો પબ્લિક સફિક્સ લિસ્ટ આધારે રિજિસ્ટરેબલ ડોમેન eTLD+1 આપમેળે કાઢી સબ-ડોમેન વચ્ચે કૂકી શેર કરવી હોય, તો [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) સાથે જોડો.

## ઉપયોગ ઉદાહરણ

`moon.pkg` માં નીચે પ્રમાણે ઉમેરો:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

મિડલવેર કન્ફિગ્યુર કરો અને RPC હેન્ડલર ફંક્શનમાં ડિવાઇસ અને યુઝર ઓળખ કાઢો:

```moonbit
// યુઝર ઓળખ ક્વેરી કૉલબેક સાથે મિડલવેર બનાવો
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL વાપસો એટલે વ્હિઝિટર, નોન-ઝીરો એટલે લોગિન કરેલ યુઝર ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC હેન્ડલર ફંક્શનમાં જરૂર મુજબ કાઢો (એક જ બેચમાં પરિણામ આપમેળે કેશ થાય)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ઇન્ટરફેસ વર્ણન

### મિડલવેર અને ડોમેન નીતિ

- `CookieI()`: ડિફૉલ્ટ ડિવાઇસ કૂકી મિડલવેર બનાવે (નામ `"i"`, ફક્ત વર્તમાન ડોમેન, ડિફૉલ્ટ 12 દિવસ રિન્યુઅલ)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: એસિન્ક્રોનસ યુઝર ઓળખ રિઝોલ્વિંગ કૉલબેક બનાવે અને જોડે છે; પછીનું વધારામાં `@srv.Request` પણ મેળવે છે
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: કૂકી નામ, ડોમેન નીતિ, `Secure` ગુણધર્મ અને `X-Forwarded-Host` ને ભરોસો કરવાની સેટિંગ
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: રિન્યુઅલ ઈન્ટરવલ અને ક્લોક સ્રોત સેટ કરવું
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: અસ્તિત્વ ધરાવતા ઇન્સ્ટન્સ માટે એસિન્ક્રોનસ યુઝર ઓળખ રિઝોલ્વર સેટ અથવા રિપ્લેસ કરવું
- `CookieI::wrap(next)`: `@srv.Layer` અમલમાં લે, ડિવાઇસ ઓળખ અને ક્વેરી કૉલબેક રિક્વેસ્ટ પ્રોપર્ટીમાં ઇન્જેક્ટ કરે અને જરૂર મુજબ `Set-Cookie` લખે
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, ફિક્સેડ ડોમેન અથવા કસ્ટમ પાર્સિંગની `Domain` નીતિ વ્યાખ્યાયિત કરવી

### ઓળખ એક્સ્ટ્રેક્શન અને ડેટા પ્રકાર

- `extract_device(ctx)`: વર્તમાન બેચનો `DeviceId` કાઢે; જો મિડલવેર જોડાયેલ ન હોય તો તાતકાલિક નવી ઓળખ બનાવે
- `extract_guest_uid(ctx)`: કન્ફિગ્યુર્ડ ક્વેરી કૉલબેક કૉલ કરી `GuestUid` કાઢે (લોગિન ન હોય તો `0`), અને `extract_uid` સાથે બેચ-ઈન-કેશ શેર કરે
- `extract_uid(ctx)`: લોગિન કરેલા યુઝરનો `Uid` કાઢે; જો ક્વેરી `0` વાપસે તો `NeedSignin` સ્ટેટસ એરર ઉભું કરે
- `DeviceId`: `to_bytes()`, `to_base64()` (22 અક્ષર રાઉટિંગ કી), `is_new()` અને `is_renewed()` પૂર પાડે છે
- `Uid` / `GuestUid`: યુઝર ઓળખ રેપર પ્રકાર, `val()` દ્વારા `UInt64` ઓળખ મેળવવાની
- `CookieError`: કન્ફિગ્યુરેશન વેરિફિકેશન એરર, જેમાં `BadDomain`, `BadName` અને `message()` શામેલ છે

### એન્કોડિંગ અને કોન્સ્ટન્ટ સહાયક

- `b64url_encode(data)` / `b64url_decode(str)`: પડિંગ વગરની base64url એન્કોડિંગ/ડીકોડિંગ
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: ડોમેન નોર્માલાઇઝેશન અને સિન્ટેક્સ વેલિડેશન સહાયક ફંક્શનો
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: કૂકી ડિફૉલ્ટ નામ, ડિફૉલ્ટ રિન્યુઅલ સેકન્ડ, ડિવાઇસ ઓળખ બાઈટ કાઉન્ટ અને મહત્તમ લાઈફટાઈમ કોન્સ્ટન્ટ
