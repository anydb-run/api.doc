# hix/captcha

Middleware para sa point-and-select na captcha at wire protocol encapsulation para sa `hix` RPC server.

Pagkatapos i-mount ang HTTP routing middleware, awtomatikong pinoproseso nito ang pagpapadala ng mga tanong sa `POST /captcha`, at kapag tinawag ng RPC handler function ang `extract_captcha`, dine-decode nito ang mga click coordinate ng user mula sa batch request extension payload, tinatawag ang underlying verification, at kapag nabigo o kulang, awtomatikong nagpapadala ng bagong tanong at `Captcha` status frame.

Ang underlying particle captcha engine ay makikita sa [captcha](https://github.com/anydb-run/api/tree/main/captcha); ang stateless seed storage na nakabase sa Valkey/Redis ay nasa [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Mga halimbawa ng paggamit

Ilagay sa `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

I-mount ang captcha middleware at i-extract at i-verify sa mga protektadong RPC endpoint:

```moonbit
// Paunlarin ang underlying captcha instance at i-mount ang middleware (default na nakikinig sa POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Tawagin ang extractor sa loob ng RPC interface na nangangailangan ng human-machine verification
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Mga detalye ng interface

### Middleware at extractor

- `DEFAULT_CAPTCHA_PATH`: Default na ruta para sa pagbuo ng challenge, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Pinakamataas na pinapayagang bilng ng bytes para sa click answer extension payload
- `CaptchaLayer(cap, path?)`: Nagpapatupad ng `@srv.Layer`, hinihinto ang `POST <path>`, nagbabalik ng `icode`-encoded na challenge at nagtatakda ng `Cache-Control: no-store`; kasabay nito, ini-inject ang verification backend para sa downstream RPC
- `Captcha()`: Uri ng marka para sa nakapasang captcha
- `extract_captcha(ctx)`: Nagde-decode ng click answer mula sa `ctx.captcha_answer()` at nagbe-verify (isang beses lang ang verification sa iisang batch); kapag kulang o nabigo ang verification, bumubuo ng bagong challenge at naglalabas ng `Status(Captcha, ...)` na may encoded na payload

### Wire protocol at mga tulong sa encoding

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Wrapper type para sa 16-byte na fixed-length na captcha seed
- `WireKind` / `WireRound` / `WireChallenge`: Mga structure ng challenge wire protocol na tumutugma sa frontend na `Captcha.hix`, sumusuporta sa `icode_encode()` at `icode_decode(bytes, limit?)`
- `ClickAnswer`: Structure ng isinumiteng sagot mula sa frontend, na naglalaman ng `seed` at array ng mga `clicks` coordinate
- `encode_challenge(ch)`: Kinokonvert ang `@captcha.Challenge` sa `WireChallenge` at ini-encode bilang bytes
- `decode_click_answer(bytes)`: Nagde-decode ng sagot mula sa client at nagbabalik ng `(seed, Array[@captcha.Click])`
