# hix/captcha

`hix` RPC servera klikšķu captcha starplika un sēriji protokola apvalks.

Pēc HTTP maršruta starplikas pievienošanas automātiski apstrādā `POST /captcha` uzdevuma izsniegšanu un, kad RPC apstrādes funkcija izsauc `extract_captcha`, no masveida pieprasījuma paplašinātās slodzes atkodē lietotāja klikšķu koordinātas, izsauc zemāka līmeņa pārbaudi un neveiksmes vai trūkuma gadījumā automātiski izsniedz jaunu uzdevumu un `Captcha` stāvokļa kadru.

Zemāka līmeņa daļiņu captcha dzinēju skatīt [captcha](https://github.com/anydb-run/api/tree/main/captcha), Valkey/Redis balstīto bezstāvokļa sēklu glabāšanu — [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Lietošanas piemērs

Importēt `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Pievienot captcha starpliku un aizsargātajos RPC galpunktos izvilkt pārbaudi:

```moonbit
// Inicializēt zemāka līmeņa captcha instanci un pievienot starpliku (noklusējumā klausās uz POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// RPC saskarnē, kur nepieciešama cilvēka un mašīnas pārbaude, izsaukt izvelkēju
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Saskarņu apraksts

### Starplikas un izvelkējs

- `DEFAULT_CAPTCHA_PATH`: noklusētais izaicinājuma ģenerēšanas maršruta ceļš `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: maksimālais pieļaujamais klikšķa atbildes paplašinātās slodzes apjoms baitos
- `CaptchaLayer(cap, path?)`: īsteno `@srv.Layer`, pārtver `POST <path>`, atgriež ar `icode` kodētu izaicinājumu un iestata `Cache-Control: no-store`, vienlaikus apakšstrūklas RPC ievadot pārbaudes aizmuguri
- `Captcha()`: captcha izturētas atzīmes tips
- `extract_captcha(ctx)`: atkodē klikšķa atbildi no `ctx.captcha_answer()` un pārbauda to (vienā partijā pārbauda tikai vienu reizi); ja atbilde trūkst vai pārbaude neizdodas, ģenerē jaunu izaicinājumu un izmet `Status(Captcha, ...)` ar kodētu slodzi

### Sēriji protokola un kodēšanas palīglīdzekļi

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: fiksēta garuma 16 baitu captcha sēklas apvalka tips
- `WireKind` / `WireRound` / `WireChallenge`: ar frontenda `Captcha.hix` saskaņotas izaicinājuma sēriji protokola struktūras, kas atbalsta `icode_encode()` un `icode_decode(bytes, limit?)`
- `ClickAnswer`: frontenda nosūtītās atbildes struktūra, kas ietver `seed` un `clicks` koordinātu masīvu
- `encode_challenge(ch)`: pārveido `@captcha.Challenge` par `WireChallenge` un kodē to baitos
- `decode_click_answer(bytes)`: atkodē klienta atbildi un atgriež `(seed, Array[@captcha.Click])`
