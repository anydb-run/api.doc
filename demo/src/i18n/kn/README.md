# demo/app

ಬಹು-ಗುರಿ ಸಂಪೂರ್ಣ ಸ್ಟ್ಯಾಕ್ ಉದಾಹರಣೆ ಅಪ್ಲಿಕೇಶನ್‌ನ ಕೋರಿ ರೂಟಿಂಗ್ ಅಸೆಂಬ್ಲಿ ಪ್ಯಾಕೇಜ್, Native ಮತ್ತು Cloudflare Workers ರನ್ಟೈಮ್‌ಗಳನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ.

ಕೋಡ್ ಜನರೇಟರ್ ಉತ್ಪಾದಿಸಿದ `/todo` ಮತ್ತು `/probe` RPC ಸೇವೆಗಳು, ಆರೋಗ್ಯ ಪರಿಶೀಲನೆ ಎಂಡ್‌ಪಾಯಿಂಟ್ `/health`, ಕ್ಲಿಕ್ ಕ್ಯಾಪ್ಚಾ, ಡಿವೈಸ್ ಕುಕೀಗಳು, ಅನುರೋಧ ದೇಹ ಪ್ರಮಾಣ ನಿಯಂತ್ರಣ, CORS, ವಾಸ್ತವಿಕ IP ವಿಶ್ಲೇಷಣೆ ಮತ್ತು ಲಿಂಕ್ ಲಾಗ್ ಮಿಡ್‌ವೇರ್‌ಗಳನ್ನು ಒಟ್ಟುಗೂಡಿಸುತ್ತದೆ.

ಉದಾಹರಣೆ ಇಂಟರ್‌ಫೇಸ್ ವ್ಯಾಖ್ಯಾನಗಳನ್ನು [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ಮತ್ತು [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ನಲ್ಲಿ ನೋಡಿ; ಜನರೇಟ್ ಮಾಡಿದ ಕೋಡ್ ಅನ್ನು [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) ನಲ್ಲಿ ನೋಡಿ.

## ಬಳಕೆ ಉದಾಹರಣೆ

`moon.pkg` ನಲ್ಲಿ ಆಮದು ಮಾಡಿಕೊಳ್ಳಿ:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ರೂಟಿಂಗ್ ಸೇವೆಯನ್ನು ನಿರ್ಮಿಸಿ ಅದನ್ನು ಹೋಸ್ಟ್ HTTP ಸರ್ವರ್‌ಗೆ ಅಳವಡಿಸಿ:

```moonbit
// ಡೀಫಾಲ್ಟ್ ಮೆಮೊರಿ ಕ್ಯಾಪ್ಚಾ ಸಂಗ್ರಹಣೆಯನ್ನು ಬಳಸಿ ಸೇವೆ ಇನ್‌ಸ್ಟಾನ್ಸ್ ಅನ್ನು ನಿರ್ಮಿಸಿ
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ಅಥವಾ ಕಸ್ಟಮ್ ಕ್ಯಾಪ್ಚಾ ಸಂಗ್ರಹಣೆಯನ್ನು ಸ್ಪಷ್ಟವಾಗಿ ನೀಡಿ (ಉದಾಹರಣೆಗೆ @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

ಆರೋಗ್ಯ ಪರಿಶೀಲನೆ, ಕ್ಯಾಪ್ಚಾ, ಸಮೂಹ RPC, ಸ್ಟ್ರೀಮಿಂಗ್ ಪುಷ್ ಮತ್ತು ಪ್ರೋಬ್ ಇಂಟರ್‌ಫೇಸ್‌ಗಳನ್ನು ಪರಿಶೀಲಿಸಲು ಸಂಪೂರ್ಣ ಎಂಡ್-ಟು-ಎಂಡ್ ಏಕೀಕರಣ ಪರೀಕ್ಷೆಯನ್ನು ನಡೆಸಿ:

```bash
moon test demo/app
```

## ಇಂಟರ್‌ಫೇಸ್ ವಿವರಣೆ

- `DEFAULT_BODY_LIMIT`: ಡೀಫಾಲ್ಟ್ ಅನುರೋಧ ದೇಹ ಬೈಟ್ ಮಿತಿ, ಸ್ಥಿರವಾಗಿ 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: ಮೆಮೊರಿ ಕ್ಯಾಪ್ಚಾ ಸಂಗ್ರಹಣೆಯನ್ನು ಬಳಸಿ ಸಂಪೂರ್ಣ `@srv.Service` ಅನ್ನು ನಿರ್ಮಿಸುತ್ತದೆ; ಸೂಕ್ತ ಉದ್ದದ ಸಾಲ್ಟ್ ಮೌಲ್ಯವನ್ನು ಒದಗಿಸದಿದ್ದರೆ ಸ್ವಯಂಚಾಲಿತವಾಗಿ ಯಾದೃಚ್ಛಿಕವಾಗಿ ರಚಿಸುತ್ತದೆ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: ಯಾವುದೇ ಅನುಷ್ಠಾನ `@captcha.Store` ಸಂಗ್ರಹಣಾ ಬ್ಯಾಕೆಂಡ್ ಅನ್ನು ಬಳಸಿ ರೂಟಿಂಗ್ ಸೇವೆಯನ್ನು ನಿರ್ಮಿಸುತ್ತದೆ; ಆರೋಗ್ಯ ಪರಿಶೀಲನೆ, ಜನರೇಟ್ ಮಾಡಿದ RPC ರೂಟ್‌ಗಳು ಮತ್ತು `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` ಅನ್ನು ಕ್ರಮವಾಗಿ ಅಳವಡಿಸುತ್ತದೆ
- `reset_demo_state()`: ಉದಾಹರಣೆ ಮೆಮೊರಿಯಲ್ಲಿರುವ ಟು-ಡೂ ಸಂಗ್ರಹಣೆಯ ಸ್ಥಿತಿಯನ್ನು ರೀಸೆಟ್ ಮಾಡುತ್ತದೆ (ಪರೀಕ್ಷಾ ಪ್ರತ್ಯೇಕತೆಗಾಗಿ)
