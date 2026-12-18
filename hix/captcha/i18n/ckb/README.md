# hix/captcha

میدڵوێری کۆدی پشتڕاستکردنەوەی کلیک و پاکێجی پرۆتۆکۆڵی هێڵ بۆ سێرڤەری RPCـی `hix`.

دوای بەستنەوەی میدڵوێری ڕێڕەوی HTTP، بە شێوەی خۆکار بابەتی `POST /captcha` بۆ ناردنی پرسیار دەجێنێتەوە؛ هەروەها کاتێک فەنکشنی پرۆسەکردنی RPC فەنکشنی `extract_captcha` بانگ دەکات، لە بارگەی فراوانکراوی داواکاریی کۆمەڵەییەوە کۆئۆردیناتی کلیکەکانی بەکارهێنەر دەکۆدبێتەوە، پشکنینی بنەڕەتی ئەنجام دەدات و لە کاتی شکست یان نەبوون، بە شێوەی خۆکار پرسیارێکی نوێ و فریمی دۆخی `Captcha` دەنێرێتەوە.

بۆ ئەنژینی بنەڕەتیی کۆدی پشتڕاستکردنەوەی پارتیکل بڕوانە [captcha](https://github.com/anydb-run/api/tree/main/captcha)، بۆ هەڵگرتنی بیستی بێ‌دۆخ بە پشتبەستن بە Valkey/Redis بڕوانە [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## نموونەی بەکارهێنان

لە `moon.pkg`ـدا هێنە ناوەوە:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

میدڵوێری کۆدی پشتڕاستکردنەوە ببەستەوە و لە ئەندپۆینتە پارێزراوەکانی RPC کۆدەکە دەربهێنە و پشتڕاستی بکەرەوە:

```moonbit
// ئەنجامی بنەڕەتیی کۆدی پشتڕاستکردنەوە دەستپێدەکات و میدڵوێرەکە دەبەستێتەوە (بە شێوەی بنەڕەتی گوێ لە POST /captcha دەگرێت)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// لە ناو ئەو ڕووکارە RPCـانەی پێویستیان بە پشتڕاستکردنەوەی مرۆڤ-ماشین هەیە، دەرهێنەرەکە بانگ بکە
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ڕوونکردنەوەی ڕووکارەکان

### میدڵوێر و دەرهێنەر

- `DEFAULT_CAPTCHA_PATH`：ڕێڕەوی بنەڕەتیی دروستکردنی چالەنج `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`：زۆرترین قەبارەی ڕێگەپێدراوی بایت بۆ بارگەی فراوانکراوی وەڵامی کلیک
- `CaptchaLayer(cap, path?)`：جێبەجێکەری `@srv.Layer`؛ داواکارییەکانی `POST <path>` ڕادەگرێت و چالەنجێکی کۆدکراوی `icode` دەگەڕێنێتەوە و `Cache-Control: no-store` دادەنێت، هەروەها بۆ RPCـی خوارەوە پشتبنەمای پشکنین تۆمار دەکات
- `Captcha()`：جۆری نیشانەی تێپەڕبوونی کۆدی پشتڕاستکردنەوە
- `extract_captcha(ctx)`：لە `ctx.captcha_answer()`ـدا وەڵامی کلیک دەکۆدبێتەوە و پشتڕاستی دەکاتەوە (لە هەمان کۆمەڵەدا تەنها جارێک پشتڕاست دەکرێتەوە)؛ ئەگەر زانیارییەکە نەبێت یان پشتڕاستکردنەوەکە شکست بهێنێت، چالەنجێکی نوێ دروست دەکات و `Status(Captcha, ...)`ـێک بە بارگەی کۆدکراو دەردەدات

### یارمەتیدەرەکانی پرۆتۆکۆڵی هێڵی و کۆدکردن

- `Seed16(bytes)` / `Seed16::try_new(bytes)`：جۆری پێچانەوەی بیستی کۆدی پشتڕاستکردنەوە بە درێژیی جێگیر 16 بایت
- `WireKind` / `WireRound` / `WireChallenge`：پێکهاتەکانی پرۆتۆکۆڵی هێڵی چالەنج کە لەگەڵ `Captcha.hix`ـی لای پێشەوە هاوتەریبن، پشتگیری لە `icode_encode()` و `icode_decode(bytes, limit?)` دەکەن
- `ClickAnswer`：پێکهاتەی وەڵامی نێردراو لە لای پێشەوە، کە `seed` و ئارایەی کۆئۆردیناتەکانی `clicks` لەخۆ دەگرێت
- `encode_challenge(ch)`: `@captcha.Challenge` دەگۆڕێت بۆ `WireChallenge` و بە بایت کۆد دەکات
- `decode_click_answer(bytes)`: وەڵامی کڕیار دەکۆدبێتەوە و `(seed, Array[@captcha.Click])` دەگەڕێنێتەوە
