# hix/captcha/vk

Redis / Valkey غا ئاساسلانغان ھالەت ساقلىمايدىغان چېكىش تەستىق كودى ئۇرۇقچىسىنى ساقلاش ئارقا سۇپىسى.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) نىڭ `Store` ئالاھىدىلىكىنى ئەمەلگە ئاشۇرىدۇ، چۈشۈرۈلگەن سىناقنىڭ ئون ئالتە خىل رەقەملىك ئۇرۇقچىسىنى TTL ئاچقۇچى بىلەن Valkey ياكى Redis كە يازىدۇ، تەكشۈرۈش ۋاقتىدا قايتا ئىشلىتىشنىڭ ئالدىنى ئېلىش ئۈچۈن ئاتوملۇق ئۆچۈرۈشنى ئىجرا قىلىدۇ؛ كۆپ نۇسخىلىق مۇلازىمەت ۋە Cloudflare Workers نىڭ ھالەت ساقلىمايدىغان ئورۇنلاشتۇرۇلۇشىغا ماس كېلىدۇ.

تەستىق كودى ئوتتۇرا ۋاسىتىسى ۋە لىنىيە پروتوكولىنىڭ قاپلىنىشىنى [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) دىن، Valkey خېرىدارىنى [vk](https://github.com/anydb-run/api/tree/main/vk) دىن كۆرۈڭ.

## ئىشلىتىش مىسالى

`moon.pkg` ئىچىگە كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` نى ئەمەلگە ئاشۇرىدىغان خالىغان خېرىدار نۇسخىسىنى يوللاپ ساقلاش سىستېمىسىنى قۇرۇپ تەستىق كودى مۇلازىمىتىگە قوشۇڭ:

```moonbit
// Valkey خېرىدارى ياكى Peer خېرىدارى ئارقىلىق ساقلاش سىستېمىسى قۇرۇڭ (كۆڭۈلدىكى ئاچقۇچ ئالدىقى قوشۇمچە "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ئارايۈز چۈشەندۈرۈشى

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` غا ئاساسلانغان تەستىق كودى ساقلاش سىستېمىسىنى قۇرىدۇ، كۆڭۈلدىكى ئاچقۇچ ئالدىقى قوشۇمچە `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` نى ئىجرا قىلىپ تەكشۈرۈلىدىغان ئۇرۇقچىنى يازىدۇ
- `Store::del(seed)`: `DEL <prefix><hex_seed>` نى ئىجرا قىلىپ ئۇرۇقچىنى ئىستېمال قىلىدۇ ۋە ئۇنىڭ مەۋجۇت يوقلۇقىنى قايتۇرىدۇ؛ ئاستى قاتلامدىكى يەتكۈزۈش ياكى پروتوكول خاتالىقلىرى بىر تۇتاش `StoreError` غا ئايلاندۇرۇلىدۇ
