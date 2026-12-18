# hix/captcha/vk

Redis / Valkey මත පදනම් වූ තත්ත්ව-රහිත ක්ලික් සත්‍යාපන කේත බීජ ගබඩා පසුපස සේවා.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) හි `Store` ලක්ෂණය ක්‍රියාත්මක කර, නිකුත් කර ඇති අභියෝගවල හයදහස්-මූලික බීජ TTL සහිත යතුරු ලෙස Valkey හෝ Redis වෙත ලියන අතර, සත්‍යාපනයේදී ප්‍රති-නැවත නැගිඳවීම වළක්වීම සඳහා පරමාණුක ඉවත් කිරීම සිදු කරයි; බහු උදාහරණ සේවා සහ Cloudflare Workers තත්ත්ව-රහිත ස්ථාපනයට සුදුසුය.

සත්‍යාපන කේත මැදිස්ථාන සහ රේඛීය ප්‍රොටෝකෝල සංවෘතිකරණය සඳහා [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) බලන්න; Valkey පාරිභෝගිකයා සඳහා [vk](https://github.com/anydb-run/api/tree/main/vk) බලන්න.

## භාවිත උදාහරණ

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` ක්‍රියාත්මක කරන ඕනෑම පාරිභෝගික උදාහරණයක් ලබා දී ගබඩාව ගොඩනඟා සත්‍යාපන කේත සේවාවට සම්බන්ධ කරන්න:

```moonbit
// Valkey පාරිභෝගිකයා හෝ Peer පාරිභෝගිකයා භාවිතයෙන් ගබඩාව ගොඩනඟන්න (සාමාන්‍ය යතුරු පෙරපද "cap:" වේ)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## අතුරුමුහුණත් විස්තර

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` මත පදනම් වූ සත්‍යාපන කේත ගබඩාවක් ගොඩනඟයි; සාමාන්‍ය යතුරු පෙරපද `"cap:"` වේ.
- `Store::put(seed, ttl_s~)`: සත්‍යාපනයට යොමු කළ බීජය ලිවීමට `SET <prefix><hex_seed> 1 EX <ttl_s>` ක්‍රියාත්මක කරයි.
- `Store::del(seed)`: බීජය පරිභෝජනය කිරීමට `DEL <prefix><hex_seed>` ක්‍රියාත්මක කර එය පැවති බව ආපසු දෙයි; යටිතල සම්ප්‍රේෂණ හෝ ප්‍රොටෝකෝල දෝෂ සියල්ල `StoreError` බවට පරිවර්තනය කෙරේ.
