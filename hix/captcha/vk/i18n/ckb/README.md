# hix/captcha/vk

پشتەوەی هەڵگرتنی تۆماری ڕەگی کۆدی پشتڕاستکردنەوەی کلیک، بێ‌دۆخ و پشتبەستوو بە Redis / Valkey.

تایبەتمەندی `Store`ـی [captcha](https://github.com/anydb-run/api/tree/main/captcha) جێبەجێ دەکات؛ ڕەگی شەست‌نظامیی چالەنجی دابەشکراو بە کلیلی خاوەن TTL لە Valkey یان Redis دەنووسێت و لە کاتی پشتڕاستکردنەوەدا سڕینەوەی ئەتۆمیک بۆ ڕێگرتن لە دووبارەناردنەوە ئەنجام دەدات. بۆ خزمەتگوزارییە فرە-نموونەییەکان و جێگیرکردنی بێ‌دۆخی Cloudflare Workers گونجاوە.

بۆ مایدڵوێری کۆدی پشتڕاستکردنەوە و پێچانەوەی پرۆتۆکۆلی هێڵی، بڕوانە [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)؛ بۆ کڕێنتی Valkey، بڕوانە [vk](https://github.com/anydb-run/api/tree/main/vk).

## نموونەی بەکارهێنان

لە `moon.pkg`ـدا هێنە ناو پڕۆژەکە:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

نموونەیەکی کڕێنت کە `@vk_client.Executor` جێبەجێ دەکات بگوازەوە بۆ دروستکردنی هەڵگرتن و پەیوەستکردن بە خزمەتگوزاریی کۆدی پشتڕاستکردنەوە:

```moonbit
// هەڵگرتن بە کڕێنتی Valkey یان Peer دروست بکە (پێشگرەکی بنەڕەتی کلیلەکان "cap:"ـە)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ڕوونکردنەوەی ڕووکارەکان

- `VkCaptchaStore(exec, prefix?)`: هەڵگرتنی کۆدی پشتڕاستکردنەوەی پشتبەستوو بە `@vk_client.Executor` دروست دەکات؛ پێشگرەکی بنەڕەتی کلیلەکان `"cap:"ـە`
- `Store::put(seed, ttl_s~)`: فەرمانی `SET <prefix><hex_seed> 1 EX <ttl_s>` جێبەجێ دەکات بۆ نووسینی ڕەگی چاوەڕێکراوی پشتڕاستکردنەوە
- `Store::del(seed)`: فەرمانی `DEL <prefix><hex_seed>` جێبەجێ دەکات بۆ بەکارهێنانی ڕەگەکە و دەگەڕێنێتەوە کە هەبووە یان نا؛ هەموو هەڵەکانی گواستنەوەی ژێرخان یان پرۆتۆکۆل بە یەکجۆری دەگۆڕدرێن بۆ `StoreError`
