# hix/captcha/vk

Redis / Valkey 'ਤੇ ਆਧਾਰਿਤ ਸਟੇਟਲੈੱਸ ਕਲਿੱਕ ਕੈਪਚਾ ਸੀਡ ਸਟੋਰੇਜ ਬੈਕਐਂਡ।

[captcha](https://github.com/anydb-run/api/tree/main/captcha) ਦੀ `Store` ਵਿਸ਼ੇਸ਼ਤਾ ਲਾਗੂ ਕਰਦਾ ਹੈ; ਜਾਰੀ ਕੀਤੇ ਚੈਲੈਂਜਾਂ ਦੇ ਹੈਕਸਾਡੈਸਿਮਲ ਸੀਡਾਂ ਨੂੰ TTL ਵਾਲੀਆਂ ਕੀਜ਼ ਵਜੋਂ Valkey ਜਾਂ Redis ਵਿੱਚ ਲਿਖਦਾ ਹੈ ਅਤੇ ਜਾਂਚ ਦੌਰਾਨ ਰੀਪਲੇਅ ਰੋਕਣ ਲਈ ਐਟਾਮਿਕ ਡਿਲੀਟ ਕਰਦਾ ਹੈ। ਕਈ ਇੰਸਟੈਂਸ ਵਾਲੀਆਂ ਸੇਵਾਵਾਂ ਅਤੇ Cloudflare Workers ਦੀ ਸਟੇਟਲੈੱਸ ਡਿਪਲਾਇਮੈਂਟ ਲਈ ਢੁਕਵਾਂ ਹੈ।

ਕੈਪਚਾ ਮਿਡਲਵੇਅਰ ਅਤੇ ਲਾਈਨ ਪ੍ਰੋਟੋਕੋਲ ਐਨਕੈਪਸੁਲੇਸ਼ਨ ਲਈ [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) ਅਤੇ Valkey ਕਲਾਇੰਟ ਲਈ [vk](https://github.com/anydb-run/api/tree/main/vk) ਵੇਖੋ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇੰਪੋਰਟ ਕਰੋ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` ਲਾਗੂ ਕਰਨ ਵਾਲੇ ਕਿਸੇ ਵੀ ਕਲਾਇੰਟ ਇੰਸਟੈਂਸ ਨੂੰ ਪਾਸ ਕਰਕੇ ਸਟੋਰੇਜ ਬਣਾਓ ਅਤੇ ਕੈਪਚਾ ਸੇਵਾ ਨਾਲ ਜੋੜੋ:

```moonbit
// Valkey ਕਲਾਇੰਟ ਜਾਂ Peer ਕਲਾਇੰਟ ਨਾਲ ਸਟੋਰੇਜ ਬਣਾਓ (ਡਿਫਾਲਟ ਕੀ ਪ੍ਰੀਫਿਕਸ "cap:" ਹੈ)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

- `VkCaptchaStore(exec, prefix?)`：`@vk_client.Executor` 'ਤੇ ਆਧਾਰਿਤ ਕੈਪਚਾ ਸਟੋਰੇਜ ਬਣਾਉਂਦਾ ਹੈ, ਡਿਫਾਲਟ ਕੀ ਪ੍ਰੀਫਿਕਸ `"cap:"` ਹੈ
- `Store::put(seed, ttl_s~)`：ਜਾਂਚਯੋਗ ਸੀਡ ਲਿਖਣ ਲਈ `SET <prefix><hex_seed> 1 EX <ttl_s>` ਨਿਫ਼ਰ ਕਰਦਾ ਹੈ
- `Store::del(seed)`：`DEL <prefix><hex_seed>` ਨਿਫ਼ਰ ਕਰਕੇ ਸੀਡ ਖਪਤ ਕਰਦਾ ਹੈ ਅਤੇ ਮੌਜੂਦਗੀ ਵਾਪਸ ਕਰਦਾ ਹੈ; ਅਧੋਲੇ ਪੱਧਰ ਦੀ ਟ੍ਰਾਂਸਮਿਸ਼ਨ ਜਾਂ ਪ੍ਰੋਟੋਕੋਲ ਗੜਬੜ ਇਕਸਾਰ `StoreError` ਵਿੱਚ ਬਦਲੀ ਜਾਂਦੀ ਹੈ
