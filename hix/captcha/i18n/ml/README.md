# hix/captcha

`hix` RPC സർവർസൈഡിനായുള്ള ക്ലിക്ക്-തിരഞ്ഞെടുക്കൽ ക്യാപ്ച മിഡിൽവെയറും വയർ പ്രോട്ടോക്കോൾ എൻകാപ്സുലേഷനും.

HTTP റൂട്ടിംഗ് മിഡിൽവെയർ മൗണ്ട് ചെയ്ത ശേഷം `POST /captcha` ചോദ്യ വിതരണം സ്വയമേവ കൈകാര്യം ചെയ്യുകയും, RPC പ്രോസസ്സിംഗ് ഫംഗ്ഷൻ `extract_captcha` വിളിക്കുമ്പോൾ ബൾക്ക് റിക്വസ്റ്റ് എക്സ്‌പാൻഷൻ പെയ്‌ലോഡിൽ നിന്ന് ഉപയോക്താവിന്റെ ക്ലിക്ക് ഫസ്തന്തുകൾ ഡീകോഡ് ചെയ്യുകയും, അടിസ്ഥാന പരിശോധന വിളിക്കുകയും, പരാജയമോ അഭാവമോ ഉണ്ടായാൽ പുതിയ ചോദ്യവും `Captcha` സ്ഥിതി ഫ്രെയിമും സ്വയമേവ വിതരണം ചെയ്യുകയും ചെയ്യുന്നു.

അടിസ്ഥാന പാർട്ടിക്കിൾ ക്യാപ്ച എൻജിൻ [captcha](https://github.com/anydb-run/api/tree/main/captcha) എന്നതിൽ കാണുക; Valkey/Redis അടിസ്ഥാനമാക്കിയ സ്റ്റേറ്റ്‌ലെസ് സീഡ് സൂക്ഷണം [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) എന്നതിൽ കാണുക.

## ഉപയോഗ ഉദാഹരണം

`moon.pkg`-ൽ ഇംപോർട്ട് ചെയ്യുക:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ക്യാപ്ച മിഡിൽവെയർ മൗണ്ട് ചെയ്ത് സംരക്ഷിത RPC എൻഡ്‌പോയിന്റുകളിൽ പരിശോധന എടുക്കുക:

```moonbit
// അടിസ്ഥാന ക്യാപ്ച ഇൻസ്റ്റൻസ് ഇനിഷ്യലൈസ് ചെയ്ത് മിഡിൽവെയർ മൗണ്ട് ചെയ്യുക (ഡീഫോൾട്ട്: POST /captcha ലിസ്റ്റൻ ചെയ്യുന്നു)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// മനുഷ്യ-യന്ത്ര പരിശോധന ആവശ്യമുള്ള RPC ഇന്റർഫേസിനുള്ളിൽ എക്സ്ട്രാക്ടർ വിളിക്കുക
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ഇന്റർഫേസ് വിവരണം

### മിഡിൽവെയറും എക്സ്ട്രാക്ടറും

- `DEFAULT_CAPTCHA_PATH`: ഡീഫോൾട്ട് ചലഞ്ച് ജനറേഷൻ റൂട്ട് പാത `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ക്ലിക്ക് ഉത്തര എക്സ്‌പാൻഷൻ പെയ്‌ലോഡിന് അനുവദനീയമായ പരമാവധി ബൈറ്റ് എണ്ണം
- `CaptchaLayer(cap, path?)`: `@srv.Layer` നടപ്പിലാക്കുന്നു; `POST <path>` ഇന്റർസെപ്റ്റ് ചെയ്ത് `icode` എൻകോഡ് ചെയ്ത ചലഞ്ച് തിരികെ നൽകുകയും `Cache-Control: no-store` സെറ്റ് ചെയ്യുകയും, അതോടൊപ്പം ഡൗൺസ്ട്രീം RPC-യ്ക്ക് പരിശോധന ബാക്കെൻഡ് ഇൻജെക്ട് ചെയ്യുകയും ചെയ്യുന്നു
- `Captcha()`: ക്യാപ്ച പാസ് മാർക്കർ ടൈപ്പ്
- `extract_captcha(ctx)`: `ctx.captcha_answer()`-ൽ നിന്ന് ക്ലിക്ക് ഉത്തരം ഡീകോഡ് ചെയ്ത് പരിശോധിക്കുന്നു (ഒരേ ബാച്ചിൽ ഒരിക്കൽ മാത്രം പരിശോധിക്കും); അഭാവമോ പരിശോധന പരാജയമോ ഉണ്ടായാൽ പുതിയ ചലഞ്ച് സൃഷ്ടിച്ച് എൻകോഡ് ചെയ്ത പെയ്‌ലോഡോടുകൂടിയ `Status(Captcha, ...)` ഉയർത്തി കാണിക്കുന്നു

### വയർ പ്രോട്ടോക്കോളും എൻകോഡിംഗ് സഹായകളും

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: സ്ഥിരം നീളമുള്ള 16 ബൈറ്റ് ക്യാപ്ച സീഡ് റാപ്പർ ടൈപ്പ്
- `WireKind` / `WireRound` / `WireChallenge`: ഫ്രണ്ട്എൻഡിലെ `Captcha.hix`-ുമായി അനുരൂപമായ ചലഞ്ച് വയർ പ്രോട്ടോക്കോൾ സ്ട്രക്ചറുകൾ; `icode_encode()`-ഉം `icode_decode(bytes, limit?)`-ഉം പിന്തുണയ്ക്കുന്നു
- `ClickAnswer`: ഫ്രണ്ട്എൻഡ് സമർപ്പിക്കുന്ന ഉത്തര സ്ട്രക്ചർ; `seed`-ഉം `clicks` ഫസ്തന സൂചികയും ഉൾക്കൊള്ളുന്നു
- `encode_challenge(ch)`: `@captcha.Challenge`-നെ `WireChallenge` ആയി പരിവർത്തനം ചെയ്ത് ബൈറ്റുകളായി എൻകോഡ് ചെയ്യുന്നു
- `decode_click_answer(bytes)`: ക്ലയന്റ് ഉത്തരം ഡീകോഡ് ചെയ്ത് `(seed, Array[@captcha.Click])` തിരികെ നൽകുന്നു
