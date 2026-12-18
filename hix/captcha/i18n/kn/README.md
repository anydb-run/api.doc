# hix/captcha

`hix` RPC ಸರ್ವರ್‌ಗಾಗಿ ವಿನ್ಯಾಸಗೊಳಿಸಿದ ಕ್ಲಿಕ್-ಆಧಾರಿತ ಕ್ಯಾಪ್ಚಾ ಮಧ್ಯವರ್ತಿ ಮತ್ತು ವೈರ್ ಪ್ರೋಟೋಕಾಲ್ ಪ್ಯಾಕೇಜಿಂಗ್.

HTTP ರೂಟಿಂಗ್ ಮಧ್ಯವರ್ತಿಯನ್ನು ಅಳವಡಿಸಿದ ನಂತರ ಸ್ವಯಂಚಾಲಿತವಾಗಿ `POST /captcha` ಪ್ರಶ್ನೆ ವಿತರಣೆಯನ್ನು ನಿರ್ವಹಿಸುತ್ತದೆ; RPC ಪ್ರೊಸೆಸರ್ ಕಾರ್ಯವು `extract_captcha` ಅನ್ನು ಕರೆಯುವಾಗ, ಬ್ಯಾಚ್ ಅನುರೋಧದ ವಿಸ್ತೃತ ಪೇಲೊಡ್‌ನಿಂದ ಬಳಕೆದಾರರ ಕ್ಲಿಕ್ ನಿರ್ದೇಶಾಂಕಗಳನ್ನು ವಿಶ್ಲೇಷಿಸಿ, ಅಡಿಪಾಯದ ಪರಿಶೀಲನೆಯನ್ನು ಕರೆಯುತ್ತದೆ; ವಿಫಲತೆ ಅಥವಾ ಅನುಪಸ್ಥಿತಿಯಿದ್ದರೆ ಸ್ವಯಂಚಾಲಿತವಾಗಿ ಹೊಸ ಪ್ರಶ್ನೆ ಮತ್ತು `Captcha` ಸ್ಥಿತಿ ಫ್ರೇಮ್ ಅನ್ನು ವಿತರಿಸುತ್ತದೆ.

ಅಡಿಪಾಯದ ಕಣ-ಕ್ಯಾಪ್ಚಾ ಎಂಜಿನ್‌ಗಾಗಿ [captcha](https://github.com/anydb-run/api/tree/main/captcha) ನೋಡಿ; Valkey/Redis ಆಧಾರಿತ ಸ್ಥಿತಿರಹಿತ ಬೀಜ ಸಂಗ್ರಹಣೆಗಾಗಿ [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) ನೋಡಿ.

## ಬಳಕೆದಾರಿಕೆ ಉದಾಹರಣೆ

`moon.pkg` ನಲ್ಲಿ ಆಮದು ಮಾಡಿಕೊಳ್ಳಿ:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ಕ್ಯಾಪ್ಚಾ ಮಧ್ಯವರ್ತಿಯನ್ನು ಅಳವಡಿಸಿ ಮತ್ತು ರಕ್ಷಿತ RPC ಎಂಡ್‌ಪಾಯಿಂಟ್‌ನಲ್ಲಿ ಪರಿಶೀಲನೆಯನ್ನು ವಿಶ್ಲೇಷಿಸಿ:

```moonbit
// ಅಡಿಪಾಯದ ಕ್ಯಾಪ್ಚಾ ಇನ್‌ಸ್ಟ್ಯಾನ್ಸ್ ಅನ್ನು ಆರಂಭಿಸಿ ಮತ್ತು ಮಧ್ಯವರ್ತಿಯನ್ನು ಅಳವಡಿಸಿ (ಡೀಫಾಲ್ಟ್‌ವಾಗಿ POST /captcha ಅನ್ನು ನಿರೀಕ್ಷಿಸುತ್ತದೆ)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// ಮಾನವ-ಯಂತ್ರ ಪರಿಶೀಲನೆ ಅಗತ್ಯವಿರುವ RPC ಇಂಟರ್ಫೇಸ್‌ನ ಒಳಗೆ ಡಿಕೋಡರ್ ಅನ್ನು ಕರೆಯಿರಿ
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ಇಂಟರ್ಫೇಸ್ ವಿವರಣೆ

### ಮಧ್ಯವರ್ತಿ ಮತ್ತು ಡಿಕೋಡರ್

- `DEFAULT_CAPTCHA_PATH`: ಡೀಫಾಲ್ಟ್ ಸವಾಲು ರಚನಾ ರೂಟಿಂಗ್ ಪಥ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ಕ್ಲಿಕ್ ಉತ್ತರದ ವಿಸ್ತೃತ ಪೇಲೊಡ್‌ಗೆ ಅನುಮತಿಸಲಾದ ಗರಿಷ್ಠ ಬೈಟ್‌ಗಳ ಸಂಖ್ಯೆ
- `CaptchaLayer(cap, path?)`: `@srv.Layer` ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸುತ್ತದೆ; `POST <path>` ಅನ್ನು ಛೇದಿಸಿ `icode` ಎನ್ಕೋಡ್ ಮಾಡಿದ ಸವಾಲನ್ನು ಹಿಂತಿರುಗಿಸಿ `Cache-Control: no-store` ಅನ್ನು ಸೆಟ್ ಮಾಡುತ್ತದೆ, ಜೊತೆಗೆ ಡೌನ್‌ಸ್ಟ್ರೀಮ್ RPC ಗೆ ಪರಿಶೀಲನಾ ಬ್ಯಾಕೆಂಡ್ ಅನ್ನು ಸುರಿಸುತ್ತದೆ
- `Captcha()`: ಕ್ಯಾಪ್ಚಾ ಪರಿಶೀಲನೆ ಪಾಸ್ ಆಗಿದೆ ಎಂಬ ಗುರುತು ಪ್ರಕಾರ
- `extract_captcha(ctx)`: `ctx.captcha_answer()` ನಿಂದ ಕ್ಲಿಕ್ ಉತ್ತರವನ್ನು ವಿಶ್ಲೇಷಿಸಿ ಪರಿಶೀಲಿಸುತ್ತದೆ (ಅದೇ ಬ್ಯಾಚ್‌ನಲ್ಲಿ ಒಮ್ಮೆ ಮಾತ್ರ ಪರಿಶೀಲಿಸುತ್ತದೆ); ಅನುಪಸ್ಥಿತ ಅಥವಾ ಪರಿಶೀಲನೆ ವಿಫಲವಾದರೆ ಹೊಸ ಸವಾಲನ್ನು ರಚಿಸಿ, ಎನ್ಕೋಡ್ ಮಾಡಿದ ಪೇಲೊಡ್‌ನೊಂದಿಗೆ `Status(Captcha, ...)` ಅನ್ನು ಎಸೆಯುತ್ತದೆ

### ವೈರ್ ಪ್ರೋಟೋಕಾಲ್ ಮತ್ತು ಎನ್ಕೋಡಿಂಗ್ ಸಹಾಯಕಗಳು

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: ಸ್ಥಿರ-ದೈರ್ಘ್ಯದ 16 ಬೈಟ್ ಕ್ಯಾಪ್ಚಾ ಬೀಜ ವೆಲ್ಪಿಂಗ್ ಪ್ರಕಾರ
- `WireKind` / `WireRound` / `WireChallenge`: ಫ್ರಂಟ್‌ಎಂಡ್‌ನ `Captcha.hix` ಗೆ ಹೊಂದಿಕೆಯಾದ ಸವಾಲು ವೈರ್ ಪ್ರೋಟೋಕಾಲ್ ಒಣ್ಣೆಗಳು; `icode_encode()` ಮತ್ತು `icode_decode(bytes, limit?)` ಅನ್ನು ಬೆಂಬಲಿಸುತ್ತವೆ
- `ClickAnswer`: ಫ್ರಂಟ್‌ಎಂಡ್ ಸಲ್ಲಿಸುವ ಉತ್ತರದ ಒಣ್ಣೆ; `seed` ಮತ್ತು `clicks` ನಿರ್ದೇಶಾಂಕ ಅರೇ ಅನ್ನು ಒಳಗೊಂಡಿದೆ
- `encode_challenge(ch)`: `@captcha.Challenge` ಅನ್ನು `WireChallenge` ಆಗಿ ಪರಿವರ್ತಿಸಿ ಬೈಟ್‌ಗಳಾಗಿ ಎನ್ಕೋಡ್ ಮಾಡುತ್ತದೆ
- `decode_click_answer(bytes)`: ಕ್ಲೈಂಟ್ ಉತ್ತರವನ್ನು ವಿಶ್ಲೇಷಿಸಿ `(seed, Array[@captcha.Click])` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ
