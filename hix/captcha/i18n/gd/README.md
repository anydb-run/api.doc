# hix/captcha

Meadhan-bhogsa agus pasgadh pròtacail loidhne airson dearbhadh-cleasaidh taghaidh air frithealaiche RPC `hix`.

Às dèidh meadhan-bhogsa ruitheadaireachd HTTP a chur an gnìomh, làimhsichear gu fèin-obrachail foillseachadh cheistean air `POST /captcha`; nuair a ghairmear `extract_captcha` ann am gnìomh làimhseachaidh RPC, thèid co-chomharran taghaidh an neach-cleachdaidh a mhì-chòdachadh bho phàirt-leudachaidh iarrtasan-bhuidhinn, thèid dearbhadh a dhèanamh leis an t-sreath ìosal, agus ma dh’fhàilligeas no ma tha iad a dhìth, thèid ceist ùr agus frèam-staid `Captcha` a chur a-mach gu fèin-obrachail.

Faic [captcha](https://github.com/anydb-run/api/tree/main/captcha) airson einnsean dearbhaidh-cleasaidh phàirticlean ìosal, agus [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) airson stòradh sìol gun staid stèidhichte air Valkey/Redis.

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Cuir an meadhan-bhogsa dearbhaidh an gnìomh agus thoir a-mach an dearbhadh aig nan h-eadar-aghaidhean RPC fo dhìon:

```moonbit
// Tòisich earrann dearbhaidh ìosal agus cuir meadhan-bhogsa an gnìomh (èist gu h-àbhaisteach ri POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Gairm an t-sgoltair taobh a-staigh eadar-aghaidh RPC a dh’fheumas dearbhadh daonna
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Mìneachadh nan eadar-aghaidhean

### Meadhan-bhogsa agus sgoltair

- `DEFAULT_CAPTCHA_PATH`: an t-slighe ruitheadaireachd àbhaisteach airson dùbhlan a chruthachadh, `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: an àireamh as motha de bhaitsean a tha ceadaichte airson pàirt-leudachaidh freagairt taghaidh
- `CaptchaLayer(cap, path?)`: a’ cur `@srv.Layer` an gnìomh, a’ gèilleadh `POST <path>` agus a’ tilleadh dùbhlan còdaichte le `icode`, a’ socrachadh `Cache-Control: no-store`, agus a’ cur cùl-taic dearbhaidh a-steach do RPC a thig às dèidh
- `Captcha()`: seòrsa comharraich gun deach an dearbhadh a shàbhaladh
- `extract_captcha(ctx)`: mì-chòdaich freagairt taghaidh bho `ctx.captcha_answer()` agus dearbhaich i (dèan dearbhadh aon uair a-mhàin airson gach buidheann); ma tha i a dhìth no ma dh’fhàilligeas an dearbhadh, cruthaich dùbhlan ùr agus cuir `Status(Captcha, ...)` le pàirt-leudachaidh còdaichte a-mach

### Cuideachadh le pròtacal loidhne agus còdachadh

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: seòrsa pasgaidh airson sìol dearbhaidh le fad seasmhach de 16 bhaitsean
- `WireKind` / `WireRound` / `WireChallenge`: structaran pròtacail loidhne dùbhlan a tha co-chòrdail ri `Captcha.hix` aig an taobh-clients, le taic do `icode_encode()` agus `icode_decode(bytes, limit?)`
- `ClickAnswer`: structar freagairt a chuireas an taobh-clients a-steach, a’ gabhail a-steach `seed` agus array de cho-chomharran `clicks`
- `encode_challenge(ch)`: tionndaidh `@captcha.Challenge` gu `WireChallenge` agus còdaich e gu baitsean
- `decode_click_answer(bytes)`: mì-chòdaich freagairt an neach-cleachdaidh agus till `(seed, Array[@captcha.Click])`
