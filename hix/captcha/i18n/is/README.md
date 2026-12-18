# hix/captcha

Smekkvalmyndarvottunarmiðlægi og línuprótökollumbúð fyrir `hix` RPC-þjón.

Eftir að HTTP-rásarmiðlæginum hefur verið fest er `POST /captcha`-útsending áskorana veld sjálfkrafa; þegar RPC-vinnslufallið kallar `extract_captcha` er smekkstaðsetningum notandans aflétt úr umfengi fjöldifyrirlagnar, kallað á neðri stigið til staðfestingar og ef staðfestingin mistekst eða gögnin vanta eru ný áskorun og `Captcha`-ástandsrammi send sjálfkrafa út.

Nánari upplýsingar um neðri stigs agna-valmyndarvottun vélinni í [captcha](https://github.com/anydb-run/api/tree/main/captcha), en ástandslaus sáðageymsla byggð á Valkey/Redis í [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Notkunardæmi

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Festið valmyndarvottunarmiðlæginum og dragið út staðfesting á verndaðum RPC-endapunkti:

```moonbit
// Stofnið neðri stigs valmyndarvottunartilurð og festið miðlæginum (sjálfgefin hlustun á POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Kallið útdregjann innan RPC-viðmóts sem krefst mann-vél-staðfestingar
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Viðmótsskýring

### Miðlægi og útdregjari

- `DEFAULT_CAPTCHA_PATH`: Sjálfgefin rás fyrir myndun áskorana `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Hámarks leyfilegt magn bætta í umfengi smekklausra svara
- `CaptchaLayer(cap, path?)`: Framkvæmir `@srv.Layer`, aflætur `POST <path>`-fyrirspurnum, skilar `icode`-kóðuðum áskorunum og setur `Cache-Control: no-store`, en setur jafnframt staðfestingarbakenda inn í niðrafstrauminn RPC
- `Captcha()`: Tegur fyrir merki um að valmyndarvottunin sé samþykkt
- `extract_captcha(ctx)`: Afléttar smekklausum svörum úr `ctx.captcha_answer()` og staðfestir þau (aðeins einu sinni í sama hóp); ef gögnin vanta eða staðfestingin mistekst er ný áskorun búin til og `Status(Captcha, ...)` með kóðuðum hlutabréfum send út

### Hjálp við línuprótökoll og kóðun

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Umbúðategur fyrir fastan 16 bætta valmyndarvottunarsáð
- `WireKind` / `WireRound` / `WireChallenge`: Áskoranarbyggingar í línuprótökollinu sem samsvara `Captcha.hix` í framenda, styðja `icode_encode()` og `icode_decode(bytes, limit?)`
- `ClickAnswer`: Svarbygging frá framenda sem inniheldur `seed` og `clicks`-stjörnum
- `encode_challenge(ch)`: Umbreytir `@captcha.Challenge` í `WireChallenge` og kóðar sem bætum
- `decode_click_answer(bytes)`: Afléttar svörum viðskiptavinarins og skilar `(seed, Array[@captcha.Click])`
