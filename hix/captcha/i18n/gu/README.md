# hix/captcha

`hix` RPC સર્વર માટે ક્લિક-આધારિત કેપ્ચા મિડલવેર અને વાયર પ્રોટોકોલ એન્કેપ્સ્યુલેશન.

HTTP રૂટિંગ મિડલવેર માઉન્ટ કર્યા પછી તે સ્વયંચાલિત રીતે `POST /captcha` પર પ્રશ્ન મોકલે છે; RPC હેન્ડલર `extract_captcha` કૉલ કરે ત્યારે બેચ રિક્વેસ્ટના એક્સ્ટેન્શન પેલોડમાંથી વપરાશકર્તાના ક્લિક કોઓર્ડિનેટ્સ ડિકોડ કરે, નીચલા સ્તરની ચકાસણી કરાવે અને નિષ્ફળતા કે ગુમાવટ પર સ્વયંચાલિત રીતે નવો પ્રશ્ન તથા `Captcha` સ્ટેટસ ફ્રેમ મોકલે છે.

નીચલા સ્તરના પાર્ટિકલ કેપ્ચા એન્જિન માટે [captcha](https://github.com/anydb-run/api/tree/main/captcha) જુઓ, Valkey/Redis પર આધારિત સ્ટેટલેસ સીડ સ્ટોરેજ માટે [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) જુઓ.

## ઉપયોગનું ઉદાહરણ

`moon.pkg`માં આયાત કરો:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

કેપ્ચા મિડલવેર માઉન્ટ કરો અને સુરક્ષિત RPC એન્ડપોઇન્ટ પર ચકાસણી મેળવો:

```moonbit
// નીચલા સ્તરના કેપ્ચા ઇન્સ્ટન્સને ઇનિશિયાલાઇઝ કરો અને મિડલવેર માઉન્ટ કરો (ડિફૉલ્ટ: POST /captcha સાંભળે છે)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// માનવ-યંત્ર ચકાસણી જરૂરી RPC ઇન્ટરફેસની અંદર એક્સ્ટ્રેક્ટર કૉલ કરો
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ઇન્ટરફેસ વિગતો

### મિડલવેર અને એક્સ્ટ્રેક્ટર

- `DEFAULT_CAPTCHA_PATH`: ડિફૉલ્ટ ચેલેન્જ જનરેશન રૂટ પાથ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ક્લિક જવાબના એક્સ્ટેન્શન પેલોડ માટેની મહત્તમ અનુમતિત બાઇટ સંખ્યા
- `CaptchaLayer(cap, path?)`: `@srv.Layer` અમલ કરે છે, `POST <path>` અવરોધે છે, `icode` એન્કોડેડ ચેલેન્જ પાછું આપે છે અને `Cache-Control: no-store` સેટ કરે છે, સાથે જ નીચલા RPC માટે ચકાસણી બેકએન્ડ ઇન્જેક્ટ કરે છે
- `Captcha()`: કેપ્ચા પાસ થયાનો ટાઇપ
- `extract_captcha(ctx)`: `ctx.captcha_answer()`માંથી ક્લિક જવાબ ડિકોડ કરીને ચકાસે છે (સમાન બેચમાં એક વાર જ ચકાસણી); ગુમાવટ અથવા ચકાસણી નિષ્ફળતા પર નવું ચેલેન્જ બનાવે છે અને એન્કોડેડ પેલોડ સાથે `Status(Captcha, ...)` ઊભું કરે છે

### વાયર પ્રોટોકોલ અને એન્કોડિંગ સહાયકો

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: 16 બાઇટ ફિક્સ-લેન્થ કેપ્ચા સીડ વ્રેપિંગ ટાઇપ
- `WireKind` / `WireRound` / `WireChallenge`: ફ્રન્ટએન્ડ `Captcha.hix` સાથે સુસંગત ચેલેન્જ વાયર પ્રોટોકોલ સ્ટ્રક્ચર, `icode_encode()` અને `icode_decode(bytes, limit?)` સપોર્ટ
- `ClickAnswer`: ફ્રન્ટએન્ડ દ્વારા સબમિટ કરાયેલો જવાબ સ્ટ્રક્ચર, જેમાં `seed` અને `clicks` કોઓર્ડિનેટ એરે છે
- `encode_challenge(ch)`: `@captcha.Challenge`ને `WireChallenge`માં રૂપાંતરિત કરીને બાઇટ્સમાં એન્કોડ કરે છે
- `decode_click_answer(bytes)`: ક્લાયન્ટ જવાબ ડિકોડ કરીને `(seed, Array[@captcha.Click])` પાછું આપે છે
