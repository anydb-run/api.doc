# hix/captcha

`hix` RPC مۇلازىمەتچى تەرەپكە يۆنىلىشكەن چېكىش تىپىدىكى كاپتچا ئوتتۇرا ۋاسىتىسى ۋە سىزىق پروتوكول قاپلىمىسى.

HTTP يول ئوتتۇرا ۋاسىتىسى ئورنىتىلغاندىن كېيىن `POST /captcha` سىناق تارقىتىشنى ئاپتوماتىك بىر تەرەپ قىلىدۇ؛ RPC بىر تەرەپ قىلىش فۇنكسىيەسى `extract_captcha` نى چاقىرغاندا توپلاملىق سۈرۈشتىكى كېڭەيتىلگەن يۈكلىمىدىن ئىشلەتكۈچىنىڭ چېكىش كوئوردىناتلىرىنى ئايرىپ چىقىرىدۇ، تۆۋەن قاتلاملىق تەكشۈرۈشنى چاقىرىدۇ، مەغلۇب بولغاندا ياكى جاۋاب يوق بولغاندا يېڭى سىناق ۋە `Captcha` ھالەت رامكىسىنى ئاپتوماتىك تارقىتىدۇ.

تۆۋەن قاتلاملىق زەررىچە كاپتچا ماخنىسى [captcha](https://github.com/anydb-run/api/tree/main/captcha) دىن قاراڭ؛ Valkey/Redis غا ئاساسلانغان ھالەتسىز ئۇرۇق ساقلاش سىستېمىسى [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) دىن قاراڭ.

## ئىشلىتىش مىسالى

`moon.pkg` ئىچىگە كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

كاپتچا ئوتتۇرا ۋاسىتىسىنى ئورنىتىپ، قوغدىلىدىغان RPC ئۇچ نۇقتىسىدا تەكشۈرۈش نەتىجىسىنى ئايرىپ چىقىرىڭ:

```moonbit
// تۆۋەن قاتلاملىق كاپتچا مىسالىنى قۇرۇپ، ئوتتۇرا ۋاسىتىسىنى ئورنىتىڭ (كۆڭۈلدىكىدەك POST /captcha نى كۈزىتىدۇ)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// ئىنسان-ماشىنا تەكشۈرۈشى كېرەك بولغان RPC ئارىلىقلىرى ئىچىدە ئايرىغۇچنى چاقىرىڭ
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ئارىلىق چۈشەندۈرۈشى

### ئوتتۇرا ۋاسىتە ۋە ئايرىغۇچ

- `DEFAULT_CAPTCHA_PATH`: كۆڭۈلدىكىدىكى سىناق ھاسىل قىلىش يول كۆرسەتكۈچ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: چېكىش جاۋابى كېڭەيتىلگەن يۈكلىمىسىنىڭ ئەڭ چوڭ رۇخسەت قىلىنغان بايت سانى
- `CaptchaLayer(cap, path?)`: `@srv.Layer` نى ئەمەلگە ئاشۇرىدۇ، `POST <path>` نى توسۇپ `icode` كودلانغان سىناقنى قايتۇرىدۇ ۋە `Cache-Control: no-store` نى تەڭشەيدۇ، شۇنداقلا تۆۋەندىكى RPC غا تەكشۈرۈش ئارقا سۇپىسىنى كىرگۈزىدۇ
- `Captcha()`: كاپتچادىن ئۆتكەنلىكنى بەلگىلەيدىغان تىپ
- `extract_captcha(ctx)`: `ctx.captcha_answer()` دىن چېكىش جاۋابىنى ئايرىپ چىقىرىپ تەكشۈرىدۇ (ئوخشاش توپلامدا پەقەت بىر قېتىملا تەكشۈرۈلىدۇ)؛ جاۋاب يوق ياكى تەكشۈرۈش مەغلۇب بولغاندا يېڭى سىناق ھاسىل قىلىپ، كودلانغان يۈكلىمىسى بار `Status(Captcha, ...)` نى تاشلايدۇ

### سىزىق پروتوكول ۋە كودلاش ياردەمچىلىرى

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: ئۇزۇنلۇقى مۇقىم 16 بايتلىق كاپتچا ئۇرۇقى قاپلاش تىپى
- `WireKind` / `WireRound` / `WireChallenge`: ئالدى تەرەپتىكى `Captcha.hix` بىلەن ماسلاشقان سىناق سىزىق پروتوكول قۇرۇلمىلىرى؛ `icode_encode()` ۋە `icode_decode(bytes, limit?)` نى قوللايدۇ
- `ClickAnswer`: ئالدى تەرەپتىن تاپشۇرۇلغان جاۋاب قۇرۇلمىسى، `seed` ۋە `clicks` كوئوردىنات ماسسىۋىسىنى ئۆز ئىچىگە ئالىدۇ
- `encode_challenge(ch)`: `@captcha.Challenge` نى `WireChallenge` غا ئايلاندۇرۇپ بايتقا كودلايدۇ
- `decode_click_answer(bytes)`: خېرىدار تەرەپنىڭ جاۋابىنى ئايرىپ چىقىرىپ `(seed, Array[@captcha.Click])` نى قايتۇرىدۇ
