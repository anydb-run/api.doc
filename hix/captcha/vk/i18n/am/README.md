# hix/captcha/vk

በRedis / Valkey ላይ የተመሠረተ ስቴትሌስ የክሊክ ካፕቻ ሲድ ማከማቻ ባክኤንድ።

የ[captcha](https://github.com/anydb-run/api/tree/main/captcha) `Store` ባህሪን ያስፈጽማል፤ የተላኩ ፈተናዎችን ሄክሳዴሲማል ሲዶችን በTTL ቁልፎች ሆነው ወደ Valkey ወይም Redis ይጽፋል፣ በማረጋገጥ ጊዜም ደጋግሞችን ለመከላከል አቶሚክ ማስወገድ ያከናውናል። ለብዙ ኢንስታንስ አገልግሎቶች እና ለCloudflare Workers ስቴትሌስ ዲፕሎይመንቶች ተስማሚ ነው።

የካፕቻ ሚድልዌር እና የላይን ፕሮቶኮል ማሸጊያዎች ለማየት [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) ይመልከቱ፣ የValkey ክላይንት ለማየት [vk](https://github.com/anydb-run/api/tree/main/vk) ይመልከቱ።

## የመጠቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor`ን የሚያስፈጽም ማንኛውንም የክላይንት ኢንስታንስ በመጥቀም ማከማቻውን ይፈጥሩና ከካፕቻ አገልግሎቱ ጋር ያያዙ፦

```moonbit
// የValkey ክላይንትን ወይም Peer ክላይንትን በመጠቀም ማከማቻ ይፍጠሩ (የቁልፍ ቅድመ-ቅጥያ በነባሪ "cap:" ነው)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## የመቻል-መሠረት ማብራሪያ

- `VkCaptchaStore(exec, prefix?)`፦ በ`@vk_client.Executor` ላይ የተመሠረተ የካፕቻ ማከማቻ ይፈጥራል፤ የቁልፍ ቅድመ-ቅጥያ በነባሪ `"cap:"` ነው።
- `Store::put(seed, ttl_s~)`፦ ለማረጋገጥ የሚጠበቅ ሲድ ለመጻፍ `SET <prefix><hex_seed> 1 EX <ttl_s>` ያስፈጽማል።
- `Store::del(seed)`፦ `DEL <prefix><hex_seed>` በመስፈጸም ሲዱን ይጠቀማል እና የነበረ መሆኑን ይመልሳል፤ በታችኛው ደረጃ ላይ የመተላለፊያ ወይም የፕሮቶኮል ስህተቶች በተመሳሳይ ወደ `StoreError` ይለወጣሉ።
