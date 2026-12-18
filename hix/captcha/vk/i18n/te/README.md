# hix/captcha/vk

Redis / Valkey ఆధారిత స్టేట్‌లెస్ క్లిక్ క్యాప్చా సీడ్ స్టోరేజ్ బ్యాకెండ్.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) యొక్క `Store` లక్షణాన్ని అమలు చేసి, జారీ చేసిన ఛాలెంజ్‌ల హెక్సాడెసిమల్ సీడ్‌లను TTLతో కూడిన కీలుగా Valkey లేదా Redisలో రాస్తుంది; ధ్రువీకరణ సమయంలో రీప్లేను నివారించడానికి అటామిక్ డిలీషన్‌ను నిర్వహిస్తుంది. మల్టి-ఇన్‌స్టాన్స్ సర్వీసులు మరియు Cloudflare Workers స్టేట్‌లెస్ డిప్లాయ్‌మెంట్‌లకు అనుకూలం.

క్యాప్చా మిడిల్‌వేర్ మరియు లైన్ ప్రోటోకాల్ ప్యాకేజింగ్ కోసం [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) చూడండి; Valkey క్లయింట్ కోసం [vk](https://github.com/anydb-run/api/tree/main/vk) చూడండి.

## ఉపయోగ ఉదాహరణ

`moon.pkg`లో ఇంపోర్ట్ చేయండి:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor`ను అమలు చేసే ఏదైనా క్లయింట్ ఇన్‌స్టాన్స్‌ను పాస్ చేసి స్టోరేజ్‌ను నిర్మించి, దాన్ని క్యాప్చా సర్వీస్‌కు అనుసంధానించండి:

```moonbit
// Valkey క్లయింట్ లేదా Peer క్లయింట్‌తో స్టోరేజ్‌ను నిర్మించండి (డిఫాల్ట్ కీ ప్రీఫిక్స్ "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ఇంటర్‌ఫేస్ వివరణ

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` ఆధారిత క్యాప్చా స్టోరేజ్‌ను నిర్మిస్తుంది; డిఫాల్ట్ కీ ప్రీఫిక్స్ `"cap:"`
- `Store::put(seed, ttl_s~)`: ధ్రువీకరణకు సిద్ధంగా ఉన్న సీడ్‌ను రాసేందుకు `SET <prefix><hex_seed> 1 EX <ttl_s>`ను నిర్వహిస్తుంది.
- `Store::del(seed)`: సీడ్‌ను వినియోగించేందుకు `DEL <prefix><hex_seed>`ను నిర్వహించి, అది ఉందా లేదా అనేది తిరిగి ఇస్తుంది; అడుగుస్థాయి ట్రాన్స్‌మిషన్ లేదా ప్రోటోకాల్ దోషాలన్నీ ఏకరీతిగా `StoreError`గా మార్చబడతాయి.
