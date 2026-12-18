# hix/cookie/psl

ಸಾರ್ವಜನಿಕ ಸಫಿಕ್ಸ್ ಪಟ್ಟಿಯ ಆಧಾರಿತ ನೋಂದಾಯಿಸಬಹುದಾದ ಡೊಮೇನ್ ವಿಶ್ಲೇಷಣೆ ಮತ್ತು ಕೂಕಿ ಡೊಮೇನ್ ನೀತಿಯ ವಿಸ್ತರಣೆ.

ಅಂತರ್ನಿರ್ಮಿತ ನಿಯಮ ಪುಸ್ತಕದ ಆಧಾರದ ಮೇಲೆ ಬಹು-ಹಂತದ ಸಾರ್ವಜನಿಕ ಸಫಿಕ್ಸ್‌ಗಳನ್ನು ತೆಗೆದುಹಾಕಿ, ಪೋರ್ಟ್ ಮತ್ತು ಅಕ್ರಮ ಅಕ್ಷರಗಳನ್ನು ಪರಿಶೀಲಿಸಿ; [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ಗಾಗಿ ಉಪಡೊಮೇನ್‌ಗಳ ನಡುವೆ ಕೂಕಿಗಳನ್ನು ಸ್ವಯಂಚಾಲಿತವಾಗಿ ಹಂಚಿಕೊಳ್ಳುವ `CookieDomain` ನೀತಿಯನ್ನು ಒದಗಿಸುತ್ತದೆ.

## ಬಳಕೆಯ ಉದಾಹರಣೆ

`moon.pkg` ನಲ್ಲಿ ಆಮದು ಮಾಡಿಕೊಳ್ಳಿ:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

ಅನುರೋಧದ ನೋಂದಾಯಿಸಬಹುದಾದ ಡೊಮೇನ್ ಅನ್ನು ಸ್ವಯಂಚಾಲಿತವಾಗಿ ಹೊರತೆಗೆದು, ಸಾಧನದ ಕೂಕಿಯನ್ನು ಹಂಚಿಕೊಳ್ಳಿ:

```moonbit
// api.example.com.cn ನ Cookie Domain ಅನ್ನು ಸ್ವಯಂಚಾಲಿತವಾಗಿ example.com.cn ಆಗಿ ನಿಯತಿಸುತ್ತದೆ
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// ನೋಂದಾಯಿಸಬಹುದಾದ ಡೊಮೇನ್ ಅನ್ನು ಪ್ರತ್ಯೇಕವಾಗಿ ವಿಶ್ಲೇಷಿಸಿ ಪರಿಶೀಲಿಸುತ್ತದೆ
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ಇಂಟರ್‌ಫೇಸ್ ವಿವರಣೆ

- `auto_tld()`: ಅನುರೋಧದ ಡೊಮೇನ್ ಆಧಾರದ ಮೇಲೆ ನೋಂದಾಯಿಸಬಹುದಾದ ಡೊಮೇನ್ eTLD+1 ಅನ್ನು ಗತಿಶೀಲವಾಗಿ ಲೆಕ್ಕಹಾಕಿ `@cookie.CookieDomain` ನೀತಿಯನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ; ಏಕ-ಟ್ಯಾಗ್ ಡೊಮೇನ್, IP ಅಥವಾ ಶುದ್ಧ ಸಾರ್ವಜನಿಕ ಸಫಿಕ್ಸ್ ಎದುರಾದಾಗ Host-Only ಗೆ ಹಿಂದಿರುಗುತ್ತದೆ
- `fixed(domain)`: ನೀಡಿದ ಮೌಲ್ಯವು ಕಾನೂನುಬದ್ಧವಾದ ಮತ್ತು ಸಾರ್ವಜನಿಕ ಸಫಿಕ್ಸ್ ಅಲ್ಲದ ನೋಂದಾಯಿಸಬಹುದಾದ ಡೊಮೇನ್ ಆಗಿದೆಯೇ ಎಂದು ಪರಿಶೀಲಿಸುತ್ತದೆ; ಪರಿಶೀಲನೆ ಯಶಸ್ವಿಯಾದರೆ ಸ್ಥಿರ `@cookie.CookieDomain` ಅನ್ನು ರಚಿಸುತ್ತದೆ, ಇಲ್ಲದಿದ್ದರೆ `@cookie.CookieError::BadDomain` ಅನ್ನು ಎಸೆಯುತ್ತದೆ
- `registrable_domain(host)`: ಮಾನಕೀಕೃತ ಹೋಸ್ಟ್‌ನಾಮದಿಂದ (ಪೋರ್ಟ್ ಮತ್ತು ಅಂತ್ಯದ ಪೂರ್ಣವಿರಾಮವನ್ನು ತೆಗೆದುಹಾಕಿ, ಪುಟ್ಟ ಅಕ್ಷರಗಳಿಗೆ ಪರಿವರ್ತಿಸಿ) ಅನುಗುಣವಾದ eTLD+1 ಅನ್ನು ವಿಶ್ಲೇಷಿಸುತ್ತದೆ; ನೀಡಿದ ಮೌಲ್ಯವು IP, localhost, ಶುದ್ಧ ಸಾರ್ವಜನಿಕ ಸಫಿಕ್ಸ್ ಅಥವಾ ಅಕ್ರಮ ಸಿಂಟ್ಯಾಕ್ಸ್ ಆಗಿದ್ದರೆ `None` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ
