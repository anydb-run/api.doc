# hix/captcha/vk

Redis / Valkey ಆಧಾರಿತ ಸ್ಟೇಟ್‌ಲೆಸ್ ಕ್ಲಿಕ್ ಕ್ಯಾಪ್ಚಾ ಸೀಡ್ ಸಂಗ್ರಹಣಾ ಬ್ಯಾಕೆಂಡ್.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) ನ `Store` ಲಕ್ಷಣವನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸಿ, ಈಗಾಗಲೇ ಜಾರಿಗೊಳಿಸಲಾದ ಚಾಲೆಂಜ್‌ಗಳ ಹೆಕ್ಸಾಡೆಸಿಮಲ್ ಸೀಡ್‌ಗಳನ್ನು TTL ಕೀಯೊಂದಿಗೆ Valkey ಅಥವಾ Redis ಗೆ ಬರೆಯುತ್ತದೆ; ಪರಿಶೀಲನೆಯ ಸಮಯದಲ್ಲಿ ರೀಪ್ಲೇ ತಡೆಗಟ್ಟಲು ಪರಮಾಣುಕ ಡಿಲೀಟ್ ಕಾರ್ಯಾಚರಣೆಯನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ. ಬಹು-ಇನ್‌ಸ್ಟಾನ್ಸ್ ಸೇವೆಗಳು ಮತ್ತು Cloudflare Workers ಸ್ಟೇಟ್‌ಲೆಸ್ ಡಿಪ್ಲಾಯ್‌ಮೆಂಟ್‌ಗಳಿಗೆ ಸೂಕ್ತ.

ಕ್ಯಾಪ್ಚಾ ಮಿಡ್‌ವೇರ್ ಮತ್ತು ಲೈನ್ ಪ್ರೋಟೋಕಾಲ್ ಪ್ಯಾಕೇಜಿಂಗ್‌ಗಾಗಿ [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) ನೋಡಿ; Valkey ಕ್ಲೈಂಟ್‌ಗಾಗಿ [vk](https://github.com/anydb-run/api/tree/main/vk) ನೋಡಿ.

## ಬಳಕೆ ಉದಾಹರಣೆ

`moon.pkg` ನಲ್ಲಿ ಆಮದು ಮಾಡಿಕೊಳ್ಳಿ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸುವ ಯಾವುದೇ ಕ್ಲೈಂಟ್ ಇನ್‌ಸ್ಟಾನ್ಸ್ ಅನ್ನು ಪಾಸ್ ಮಾಡಿ ಸ್ಟೋರೇಜ್ ಅನ್ನು ನಿರ್ಮಿಸಿ ಮತ್ತು ಕ್ಯಾಪ್ಚಾ ಸೇವೆಗೆ ಸಂಯೋಜಿಸಿ:

```moonbit
// Valkey ಕ್ಲೈಂಟ್ ಅಥವಾ Peer ಕ್ಲೈಂಟ್ ಬಳಸಿ ಸ್ಟೋರೇಜ್ ಅನ್ನು ನಿರ್ಮಿಸಿ (ಡೀಫಾಲ್ಟ್ ಕೀ ಪ್ರೀಫಿಕ್ಸ್ "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ಇಂಟರ್‌ಫೇಸ್ ವಿವರಣೆ

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` ಆಧಾರಿತ ಕ್ಯಾಪ್ಚಾ ಸ್ಟೋರೇಜ್ ಅನ್ನು ನಿರ್ಮಿಸುತ್ತದೆ; ಡೀಫಾಲ್ಟ್ ಕೀ ಪ್ರೀಫಿಕ್ಸ್ `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` ಅನ್ನು ನಿರ್ವಹಿಸಿ ಪರಿಶೀಲನೆಗೆ ಇರಿಸಲಾದ ಸೀಡ್ ಅನ್ನು ಬರೆಯುತ್ತದೆ
- `Store::del(seed)`: `DEL <prefix><hex_seed>` ಅನ್ನು ನಿರ್ವಹಿಸಿ ಸೀಡ್ ಅನ್ನು ಬಳಸಿ ಮುಗಿಸಿ, ಅದು ಅಸ್ತಿತ್ವದಲ್ಲಿತ್ತೇ ಎಂಬುದನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ; ಅಡಿಪಾಯದ ಸಂಪ್ರೇಕ್ಷಣೆ ಅಥವಾ ಪ್ರೋಟೋಕಾಲ್ ದೋಷಗಳನ್ನು ಏಕೀಕೃತವಾಗಿ `StoreError` ಗೆ ಪರಿವರ್ತಿಸುತ್ತದೆ
