# hix/captcha

ለ`hix` RPC አገልጋይ የመምታት-ለማረጋገጥ (captcha) የመካከለኛ ማህተምና የመስመር ፕሮቶኮል ማሸጊያ።

HTTP ሮውት መካከለኛ ማህተም ከተጣመረ በኋላ `POST /captcha`ን በራሱ በመቀበል የጥያቄ ላግባታ ይጠግናል፤ ከRPC ማስኬያ ተግባር `extract_captcha` ሲጠራ ደግሞ ከቡድናዊ ጥያቄ ተጨማሪ ጭነት ውስጥ የተጠቃሚውን የመምታት መጋጠሚያዎች ይፈልጣል፣ የታችኛውን ማረጋገጫ ይጠራል፣ እንዲሁም ሲከሽፍ ወይም ሲጎድል አዲስ ጥያቄና `Captcha` ሁኔታ ፍሬም በራሱ ይላካል።

የታችኛውን የቅንጣት የማረጋገጫ ኢንጅን [captcha](https://github.com/anydb-run/api/tree/main/captcha) ይመልከቱ፤ በValkey/Redis ላይ የተመሠረተውን ሁኔታ-አልባ የመነሻ እሴት ማከማቻ [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) ይመልከቱ።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

የማረጋገጫ መካከለኛ ማህተሙን አጣምረው በሚጠበቁ RPC ጫፎች ላይ ይፈልጉና ያረጋግጡ፦

```moonbit
// የታችኛውን የማረጋገጫ ኢንስታንስ አስጀምረው መካከለኛ ማህተሙን አጣምሩ (በነባሪ `POST /captcha`ን ይከታተላል)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// የሰውና ማሽን ማረጋገጫ የሚያስፈልጋቸውን RPC ኢንተርፌሶች ውስጥ ማውጫውን ጠሩ
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## የኢንተርፌስ መግለጫ

### መካከለኛ ማህተምና ማውጫ

- `DEFAULT_CAPTCHA_PATH`፦ የነባሪ የፈተና ማመንጫ ሮውት መንገድ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`፦ የመምታት መልስ ተጨማሪ ጭነት ሊደርስበት የሚችለው ከፍተኛ የባይቶች ቁጥር
- `CaptchaLayer(cap, path?)`፦ `@srv.Layer`ን ይተገብራል፤ `POST <path>`ን በመከለክል `icode` በተሞላበት ፈተና ይመልሳልና `Cache-Control: no-store` ያደርጋል፣ በተጨማሪም ለቀጣዩ RPC የማረጋገጫ ባክኤንድ ያስገባል
- `Captcha()`፦ የማረጋገጫውን ማለፍ የሚያመለክት ዓይነት
- `extract_captcha(ctx)`፦ ከ`ctx.captcha_answer()` ውስጥ የመምታት መልሱን በመፍታት ያረጋግጣል (በአንድ ቡድን ውስጥ አንድ ጊዜ ብቻ ያረጋግጣል)፤ መልሱ ሲጎድል ወይም ማረጋገጫው ሲከሽፍ አዲስ ፈተና ይፈጥራልና ኮድ በተሞላበት `Status(Captcha, ...)` ይለቃል

### የመስመር ፕሮቶኮልና የኮዲንግ እርዳታዎች

- `Seed16(bytes)` / `Seed16::try_new(bytes)`፦ ቋሚ 16 ባይቶች የማረጋገጫ መነሻ እሴትን የሚያሸግር ዓይነት
- `WireKind` / `WireRound` / `WireChallenge`፦ ከፊትኛው `Captcha.hix` ጋር የሚዛመዱ የፈተና መስመር ፕሮቶኮል መዋቅሮች፤ `icode_encode()`ንና `icode_decode(bytes, limit?)`ን ይደግፋሉ
- `ClickAnswer`፦ ፊትኛው ወገን የሚልከው የመልስ መዋቅር፤ `seed`ንና የ`clicks` መጋጠሚያዎችን ስብስብ ይይዛል
- `encode_challenge(ch)`፦ `@captcha.Challenge`ን ወደ `WireChallenge` በመለወጥ ወደ ባይቶች ይቀይራል
- `decode_click_answer(bytes)`፦ የደንበኛውን መልስ በመፍታት `(seed, Array[@captcha.Click])` ይመልሳል
