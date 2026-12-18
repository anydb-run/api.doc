# hix/captcha/vk

Redis / Valkey પર આધારિત સ્ટેટલેસ ક્લિક કેપ્ચા સીડ સ્ટોરેજ બેકએન્ડ.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) ની `Store` વિશેષતા અમલ કરે છે; ચેલેન્જના હેક્સાડેસિમલ સીડને TTL ધારી કીમાં Valkey અથવા Redis માં લખે છે અને ચકાસણી દરમિયાન રિપ્લે પ્રતિરોધ માટે એટોમિક ડિલીટ કરે છે, મલ્ટી-ઇન્સ્ટન્સ સેવાઓ અને Cloudflare Workers ના સ્ટેટલેસ ડિપ્લોયમેન્ટ માટે યોગ્ય.

કેપ્ચા મિડલવેર અને લાઇન પ્રોટોકોલ પેકેજિંગ માટે [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) જુઓ, Valkey ક્લાઇન્ટ માટે [vk](https://github.com/anydb-run/api/tree/main/vk) જુઓ.

## ઉપયોગનું ઉદાહરણ

`moon.pkg` માં આમદ કરો:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` અમલ કરતા કોઈપણ ક્લાઇન્ટ ઇન્સ્ટન્સ પાસ કરીને સ્ટોરેજ બનાવો અને કેપ્ચા સેવા સાથે જોડો:

```moonbit
// Valkey ક્લાઇન્ટ અથવા Peer ક્લાઇન્ટ વડે સ્ટોરેજ બનાવો (ડિફૉલ્ટ કી પ્રીફિક્સ "cap:" છે)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ઇન્ટરફેસ વિવરણ

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` પર આધારિત કેપ્ચા સ્ટોરેજ બનાવે છે, ડિફૉલ્ટ કી પ્રીફિક્સ `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` ચલાવીને ચકાસણી માટેનું સીડ લખે છે
- `Store::del(seed)`: `DEL <prefix><hex_seed>` ચલાવીને સીડ વાપરે છે અને તે હાજર છે કે નહીં તે પાછું આપે છે, નીચલી સ્તરના ટ્રાન્સમિશન અથવા પ્રોટોકોલ ત્રુટિઓ એકરૂપ રીતે `StoreError` માં રૂપાંતરિત થાય છે
