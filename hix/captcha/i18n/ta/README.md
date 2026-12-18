# hix/captcha

`hix` RPC சேவைப் பக்கத்திற்கான கிளிக் சரிபார்ப்பு மிடில்வேரும் லைன் புரோட்டோகால் பொதியாக்கமும்.

HTTP ரூட்டிங் மிடில்வேரை மவுண்ட் செய்த பிறகு, `POST /captcha` கேள்விகளைத் தானாகக் கையாளும்; RPC செயல்பாட்டுச் சார்பு `extract_captcha`-ஐ அழைக்கும்போது, தொகுதி கோரிக்கை விரிவாக்கப் பயன்பாட்டிலிருந்து பயனரின் கிளிக் ஆயத்தொலைவுகளை விலக்கி, அடிப்படைச் சரிபார்ப்பை அழைக்கும்; தோல்வி அல்லது தகவல் இல்லாதபோது புதிய கேள்வியையும் `Captcha` நிலை ஃபிரேமையும் தானாக வழங்கும்.

அடிப்படைத் துகள் சரிபார்ப்பு எஞ்சினை [captcha](https://github.com/anydb-run/api/tree/main/captcha) இல் காண்க; Valkey/Redis அடிப்படையிலான நிலையற்ற விதைச் சேமிப்பை [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) இல் காண்க.

## பயன்பாட்டு எடுத்துக்காட்டு

`moon.pkg` இல் இறக்குமதி செய்யவும்:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

சரிபார்ப்பு மிடில்வேரை மவுண்ட் செய்து, பாதுகாக்கப்பட்ட RPC முனையங்களில் சரிபார்ப்பைப் பிரித்தெடுக்கவும்:

```moonbit
// அடிப்படைச் சரிபார்ப்பு உதாரணத்தைத் தொடக்கநிலைப்படுத்தி மிடில்வேரை மவுண்ட் செய்யவும் (இயல்புநிலையில் POST /captcha-ஐக் கண்காணிக்கும்)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// மனித-யந்திர சரிபார்ப்பு தேவையுள்ள RPC இடைமுகங்களுக்குள் பிரித்தெடுப்பாளரை அழைக்கவும்
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## இடைமுக விளக்கம்

### மிடில்வேரும் பிரித்தெடுப்பாளரும்

- `DEFAULT_CAPTCHA_PATH`: இயல்புநிலை சவால் உருவாக்கும் ரூட் பாதை `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: கிளிக் பதில் விரிவாக்கப் பயன்பாட்டிற்கான அதிகபட்ச அனுமதிக்கப்பட்ட பைட்டுகள்
- `CaptchaLayer(cap, path?)`: `@srv.Layer`-ஐ செயல்படுத்தி, `POST <path>`-ஐத் தடுத்து `icode` குறியாக்கப்பட்ட சவாலைத் திருப்பி, `Cache-Control: no-store`-ஐ அமைக்கும்; அதேவேளையில் கீழ்நிலை RPC-க்கு சரிபார்ப்பு பின்னணியையும் செலுத்தும்
- `Captcha()`: சரிபார்ப்பு நிறைவேறியதைக் குறிக்கும் வகை
- `extract_captcha(ctx)`: `ctx.captcha_answer()`-இலிருந்து கிளிக் பதிலை விலக்கி சரிபார்க்கும் (ஒரே தொகுதியில் ஒருமுறை மட்டுமே சரிபார்க்கும்); தகவல் இல்லையெனில் சரிபார்ப்பு தோல்வியடைந்தால், புதிய சவாலை உருவாக்கி குறியாக்கப்பட்ட பயன்பாட்டுடன் `Status(Captcha, ...)`-ஐப் புறப்படுத்தும்

### லைன் புரோட்டோகாலும் குறியாக்க உதவிகளும்

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: நிலையான 16 பைட்டு சரிபார்ப்பு விதையைச் சுற்றிவளைக்கும் வகை
- `WireKind` / `WireRound` / `WireChallenge`: முன்புற `Captcha.hix`-உடன் ஒத்திசைக்கப்பட்ட சவால் லைன் புரோட்டோகால் கட்டமைப்புகள்; `icode_encode()` மற்றும் `icode_decode(bytes, limit?)` ஆகியவற்றை ஆதரிக்கின்றன
- `ClickAnswer`: முன்புறம் அனுப்பும் பதில் கட்டமைப்பு; `seed` மற்றும் `clicks` ஆயத்தொலைவுத் தொகுப்பைக் கொண்டுள்ளது
- `encode_challenge(ch)`: `@captcha.Challenge`-ஐ `WireChallenge`-ஆக மாற்றி பைட்டுகளாகக் குறியாக்கும்
- `decode_click_answer(bytes)`: கிளையென்ட் பதிலை விலக்கி `(seed, Array[@captcha.Click])`-ஐத் திருப்பித் தரும்
