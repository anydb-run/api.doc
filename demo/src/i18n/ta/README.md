# demo/app

பல-இலக்கு முழு-ஸ்டாக் மாதிரி பயன்பாட்டின் முக்கிய ரூட்டிங் அமைப்பு பேக்கேஜ்; Native மற்றும் Cloudflare Workers இயக்கங்களை ஆதரிக்கிறது.

கோடு உருவாக்கியால் உருவாக்கப்பட்ட `/todo` மற்றும் `/probe` RPC சேவைகள், ஆரோக்கியச் சோதனை எண்ட்பாயிண்ட் `/health`, கிளிக் CAPTCHA, சாதன Cookie, கோரிக்கை உடல் வேகக் கட்டுப்பாடு, CORS, உண்மையான IP பகுப்பாய்வு மற்றும் இணைப்பு லாக் மிடில்வேர்களை ஒருங்கிணைக்கிறது.

மாதிரி இடைமுக வரையறைகளை [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) மற்றும் [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ஆகியவற்றிலும், உருவாக்கப்பட்ட கோட்டை [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) இலும் காணலாம்.

## பயன்பாட்டு மாதிரி

`moon.pkg`-ல் இதை இறக்குமதி செய்யவும்:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ரூட்டிங் சேவையைக் கட்டமைத்து, அதை வைப்பு HTTP சேவையில் இணைக்கவும்:

```moonbit
// இயல்புநிலை நினைவக CAPTCHA சேமிப்பைப் பயன்படுத்தி சேவை உதாரணத்தை உருவாக்கவும்
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// அல்லது தனிப்பயன் CAPTCHA சேமிப்பைத் தெளிவாக வழங்கவும் (எ.கா. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

முழு-முனை ஒருங்கிணைப்புச் சோதனையை இயக்கி, ஆரோக்கியச் சோதனை, CAPTCHA, தொகுதி RPC, ஸ்ட்ரீம் புஷ் மற்றும் கண்டறிதல் இடைமுகங்களைச் சரிபார்க்கவும்:

```bash
moon test demo/app
```

## இடைமுக விளக்கம்

- `DEFAULT_BODY_LIMIT`: இயல்புநிலை கோரிக்கை உடலின் பைட்டு வரம்பு; நிரந்தரமாக 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: நினைவக CAPTCHA சேமிப்பைப் பயன்படுத்தி முழுமையான `@srv.Service`-ஐ உருவாக்குகிறது; செல்லுபடியாகும் நீளமுள்ள உப்பு மதிப்பு வழங்கப்படாவிட்டால் தானாகவே சீரற்ற மதிப்பு உருவாக்கப்படுகிறது
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store`-ஐச் செயல்படுத்தும் எந்தவொரு சேமிப்புப் பின்னாலையும் பயன்படுத்தி ரூட்டிங் சேவையை உருவாக்குகிறது; ஆரோக்கியச் சோதனை, உருவாக்கப்பட்ட RPC ரூட்கள் மற்றும் `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` ஆகியவற்றை வரிசையாக இணைக்கிறது.
- `reset_demo_state()`: மாதிரி நினைவகத்திலுள்ள செய்யவேண்டியவை சேமிப்பு நிலையை மீட்டமைக்கிறது (சோதனை தனிமைப்படுத்தலுக்காக)
