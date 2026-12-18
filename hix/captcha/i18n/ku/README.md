# hix/captcha

Navgîna rastkirina bi hilbijartinê û pakêta protokola xêzî ji bo aliyê xizmeta RPC ya `hix`.

Piştî girêdana navgîna rêya HTTP, bi awayê xweber belavkirina pirsên `POST /captcha` tê meşandin; dema fonksiyona pêvajoya RPC `extract_captcha` bixe, ji barê zêdekirî yê daxwazên komî koordînatên hilbijartina bikarhêneran vedikole, kontrola bingehîn dixebitîne û dema têk biçe an tune be, bi awayê xweber pirsên nû û çarçoveya rewşa `Captcha` dişîne.

Motora bingehîn a rastkirina bi parçeyan li [captcha](https://github.com/anydb-run/api/tree/main/captcha) ye; hilanîna tomarkirî ya bêdewlet a li ser Valkey/Redis li [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) ye.

## Mînakên bikaranînê

Di `moon.pkg` de tê bixin:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Navgîna rastkirinê girêde û li ser xalên RPC yên parastî kontrolê derxîne:

```moonbit
// Mîna bingehîn a rastkirinê destpêke û navgîniyê girêde (bi awayê bingehîn li POST /captcha guhdarî dike)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Di nav navberên RPC yên ku kontrola mirov-makîneyê dixwazin de derxînerê bixe
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Şiroveya navberan

### Navgîn û derxîner

- `DEFAULT_CAPTCHA_PATH`: Rêya bingehîn a çêkirina pirsan `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Hejmara herî zêde ya baytan destûrdayî ji bo barê zêdekirî yê bersiva hilbijartinê
- `CaptchaLayer(cap, path?)`: `@srv.Layer` pêk tîne; `POST <path>` asteng dike, pirsên bi kodkirina `icode` vedigere û `Cache-Control: no-store` datîne, herwiha ji bo RPC-ya jêrîn paşxaneya kontrolê têxîne
- `Captcha()`: Tîpa nîşankirina derbasbûna rastkirinê
- `extract_captcha(ctx)`: Ji `ctx.captcha_answer()` bersiva hilbijartinê vedikole û kontrol dike (di heman komê de tenê carekê tê kontrolkirin); dema tune be an kontrol têk biçe, pirsên nû çêdike û `Status(Captcha, ...)` bi barê kodkirî derdixe

### Alîkariyên protokola xêzî û kodkirinê

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Tîpa pêçayî ya tomarkirina rastkirinê ya bi dirêjahiya sabît a 16 baytan
- `WireKind` / `WireRound` / `WireChallenge`: Struktûrên protokola xêzî yên pirsan ku bi `Captcha.hix` ya aliyê pêş ve li hev tên; `icode_encode()` û `icode_decode(bytes, limit?)` piştgirî dikin
- `ClickAnswer`: Struktura bersiva ku aliyê pêş dişîne, bi `seed` û rêze koordînatên `clicks`
- `encode_challenge(ch)`: `@captcha.Challenge` vediguherîne `WireChallenge` û bi baytan kod dike
- `decode_click_answer(bytes)`: Bersiva xerîdarê vedikole û `(seed, Array[@captcha.Click])` vedigere
