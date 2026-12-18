# hix/captcha

Middleware ya uthibitishaji wa kubonyeza na ufungashaji wa protokoli ya waya kwa seva ya RPC ya `hix`.

Baada ya kuunganisha middleware ya njia ya HTTP, inahudumisha kiotomatiki utoaji wa swali kwa `POST /captcha`, na wakati funksi ya uchakataji wa RPC inapoitia `extract_captcha`, inachanganua kutoka payload ya ziada ya ombi la wingi viwianishi vya kubonyeza vya mtumiaji, inaitia mfumo wa chini wa uthibitishaji, na ikiwa uthibitishaji umeshindwa au data haipo, inatoa kiotomatiki swali jipya pamoja na fremu ya hali ya `Captcha`.

Kwa injini ya chini ya uthibitishaji wa chembechembe, angalia [captcha](https://github.com/anydb-run/api/tree/main/captcha); kwa uhifadhi usio na hali wa mbegu kwenye Valkey/Redis, angalia [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Unganisha middleware ya uthibitishaji na uchanganue uthibitishaji kwenye ncha za RPC zililindwa:

```moonbit
// Anzisha mfumo wa chini wa uthibitishaji na uunganishe middleware (kwa chaguo msingi inasikiliza POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Ndani ya kiolesura cha RPC kinachohitaji uthibitishaji wa binadamu dhidi ya mashine, itia kivunji
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Maelezo ya kiolesura

### Middleware na kivunji

- `DEFAULT_CAPTCHA_PATH`: Njia ya chaguo msingi ya njia ya urekebishaji kwa kuzalisha changamoto, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Idadi ya juu inayoruhusiwa ya baiti za payload ya ziada ya jibu la kubonyeza
- `CaptchaLayer(cap, path?)`: Hutekeleza `@srv.Layer`, huzuia `POST <path>`, hurudisha changamoto iliyosimbwa kwa `icode` na hweka `Cache-Control: no-store`; pia huingiza mfumo wa nyuma wa uthibitishaji kwa RPC zinazofuata
- `Captcha()`: Aina ya alama ya uthibitishaji uliopitishwa
- `extract_captcha(ctx)`: Huchanganua jibu la kubonyeza kutoka katika `ctx.captcha_answer()` na kulithibitisha (kwa kila kundi la ombi huthibitisha mara moja tu); ikiwa data haipo au uthibitishaji umeshindwa, huzalisha changamoto mpya na kutoa `Status(Captcha, ...)` yenye payload iliyosimbwa

### Protokoli ya waya na msaada wa usimbaji

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Aina ya kifungashio ya mbegu ya uthibitishaji yenye urefu thabiti wa baiti 16
- `WireKind` / `WireRound` / `WireChallenge`: Miundo ya protokoli ya waya ya changamoto inayolingana na `Captcha.hix` ya upande wa mbele, inayounga mkono `icode_encode()` na `icode_decode(bytes, limit?)`
- `ClickAnswer`: Muundo wa jibu linalotumwa na upande wa mbele, wenye `seed` na orodha ya viwianishi vya `clicks`
- `encode_challenge(ch)`: Hageuza `@captcha.Challenge` kuwa `WireChallenge` na kuwasilisha kama baiti
- `decode_click_answer(bytes)`: Huchanganua jibu la mteja na kurudisha `(seed, Array[@captcha.Click])`
