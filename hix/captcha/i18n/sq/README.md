# hix/captcha

Middleware i verifikimit me klikim të pikave dhe paketim i protokollit të linjës për serverin RPC `hix`.

Pas montimit të middleware-it të rrugëzimit HTTP, përpunon automatikisht dërgimin e pyetjeve në `POST /captcha` dhe, kur funksioni i përpunimit RPC thërret `extract_captcha`, dekodon koordinatat e klikimeve të përdoruesit nga ngarkesa e zgjeruar e kërkesave në grup, thërret verifikimin bazë dhe, në rast dështimi ose mungese, dërgon automatikisht një pyetje të re dhe një kuadër të gjendjes `Captcha`.

Motori bazë i verifikimit me grimca shihet te [captcha](https://github.com/anydb-run/api/tree/main/captcha); ruajtja pa gjendje e farave me Valkey/Redis shihet te [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Shembull përdorimi

Importoni në `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montoni middleware-in e verifikimit dhe nxirrni verifikimin në pikat e fundit RPC të mbrojtura:

```moonbit
// Filloni instancën bazë të verifikimit dhe montoni middleware-in (në default dëgjon POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Thërrisni nxjerrësin brenda ndërfaqes RPC që kërkon verifikim njeri-makinë
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Dokumentim i ndërfaqes

### Middleware dhe nxjerrës

- `DEFAULT_CAPTCHA_PATH`: rruga e default e rrugëzimit për gjenerimin e sfidës `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: numri maksimal i lejuar i baitëve për ngarkesën e zgjeruar të përgjigjes së klikimit
- `CaptchaLayer(cap, path?)`: implementon `@srv.Layer`, bllokon `POST <path>`, kthen një sfidë të koduar me `icode` dhe vendos `Cache-Control: no-store`; njëkohësisht injekton backend-in e verifikimit për RPC-të pasuese
- `Captcha()`: lloj shenjëzuesi për kalimin e verifikimit
- `extract_captcha(ctx)`: dekodon përgjigjen e klikimit nga `ctx.captcha_answer()` dhe e verifikon (verifikohet vetëm një herë për të njëjtin grup); në rast mungese ose dështimi të verifikimit, gjeneron një sfidë të re dhe hedh `Status(Captcha, ...)` me ngarkesë të koduar

### Ndihmëse për protokollin e linjës dhe kodimin

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: lloj paketuesi për farë verifikimi me gjatësi fikse prej 16 baitësh
- `WireKind` / `WireRound` / `WireChallenge`: struktura e protokollit të linjës për sfidën, në përputhje me `Captcha.hix` të front-end-it; mbështet `icode_encode()` dhe `icode_decode(bytes, limit?)`
- `ClickAnswer`: struktura e përgjigjes së dërguar nga front-end-i, që përmban `seed` dhe një varg koordinatash `clicks`
- `encode_challenge(ch)`: shndërron `@captcha.Challenge` në `WireChallenge` dhe e kodon në baitë
- `decode_click_answer(bytes)`: dekodon përgjigjen e klientit dhe kthen `(seed, Array[@captcha.Click])`
