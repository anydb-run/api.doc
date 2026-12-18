# hix/captcha

Meddiantydd CAPTCHA dewis pwynt a phacio protocol llinell ar gyfer gwasanaeth RPC `hix`.

Ar ôl mowntio'r meddiantydd llwybr HTTP, mae'n trin y darganfod her `POST /captcha` yn awtomatig, ac pan fo ffwythiant gweithredol RPC yn galw `extract_captcha`, mae'n dadcodio cyfesurynnau clic y defnyddiwr o'r payload estynedig ym mhob cais grŵp, yn galw'r wirio sylfaenol, ac os bydd yn methu neu'n absennol, yn darganfod her newydd a ffrâm statws `Captcha` yn awtomatig.

Gweler [captcha](https://github.com/anydb-run/api/tree/main/captcha) am y peiriant CAPTCHA gronynnau sylfaenol; gweler [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) am y storfa had di-drafferth sy'n seiliedig ar Valkey/Redis.

## Enghraifft defnydd

Yn `moon.pkg`, ymgorfforwch:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Mowntiwch y meddiantydd CAPTCHA a thynnwch y wirio mewn pwyntiau terfyn RPC a ddiogelir:

```moonbit
// Cychwyn y deallwedd CAPTCHA sylfaenol a mowntio'r meddiantydd (yn gwrando ar `POST /captcha` yn ddiofyn)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Galw'r tynnwr o fewn y rhyngwyneb RPC sydd angen wirio dyn-mesur
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Disgrifiad y rhyngwyneb

### Meddiantydd a thynnwr

- `DEFAULT_CAPTCHA_PATH`: llwybr diofyn ar gyfer cynhyrchu her `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: y nifer fwyaf o feintiau a ganiateir ar gyfer y payload estynedig ateb clic
- `CaptchaLayer(cap, path?)`: gweithrediad o `@srv.Layer` sy'n rhwystro `POST <path>`, yn dychwelyd her wedi'i chodio ag `icode` ac yn gosod `Cache-Control: no-store`, ac yn chwistrellu'r cefndir wirio i'r RPC islaw
- `Captcha()`: math o farc sy'n nodi bod y CAPTCHA wedi'i basio
- `extract_captcha(ctx)`: dadcodio'r ateb clic o `ctx.captcha_answer()` a'i wirio (dim ond unwaith y gwireddir hyn mewn grŵp); os yw'n absennol neu'n methu, cynhyrchir her newydd a chodir `Status(Captcha, ...)` â phayload wedi'i chodio

### Protocol llinell a chymorth codi

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: math pecyn ar gyfer had CAPTCHA 16 feint o hyfedd bennod
- `WireKind` / `WireRound` / `WireChallenge`: strwythurau protocol llinell her sy'n cyfateb i `Captcha.hix` y blaen, sy'n cefnogi `icode_encode()` a `icode_decode(bytes, limit?)`
- `ClickAnswer`: strwythur yr ateb a anfonir gan y blaen, sy'n cynnwys `seed` a chyfres o gyfesurynnau `clicks`
- `encode_challenge(ch)`: trosi `@captcha.Challenge` yn `WireChallenge` a'i chodio'n feintiau
- `decode_click_answer(bytes)`: dadcodio ateb y cleient a dychwelyd `(seed, Array[@captcha.Click])`
