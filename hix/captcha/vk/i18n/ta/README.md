# hix/captcha/vk

Redis / Valkey அடிப்படையிலான நிலையற்ற கிளிக் சரிபார்ப்பு விதைச் சேமிப்பு பின்னணி.

[captcha](https://github.com/anydb-run/api/tree/main/captcha)-இன் `Store` பண்பைச் செயல்படுத்துகிறது; ஏற்கனவே வழங்கப்பட்ட சவால்களின் பதினாறு அடிப்படை விதைகளை TTL முத்திரையுடன் Valkey அல்லது Redis-இல் எழுதுகிறது, மேலும் சரிபார்ப்பின்போது மறுபயன்பாட்டைத் தடுக்க அணுநீக்கத்தைச் செயல்படுத்துகிறது. பல-இன்ஸ்டன்ஸ் சேவைகள் மற்றும் Cloudflare Workers நிலையற்ற விநியோகங்களுக்கு ஏற்றது.

சரிபார்ப்பு மிடில்வேர் மற்றும் லைன் புரோட்டோகால் பொதிப்புகளை [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)-இலும், Valkey கிளையண்ட்டை [vk](https://github.com/anydb-run/api/tree/main/vk)-இலும் காண்க.

## பயன்பாட்டு எடுத்துக்காட்டு

`moon.pkg`-இல் இவ்வாறு இணைக்கவும்:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor`-ஐச் செயல்படுத்தும் எந்தவொரு கிளையண்ட் உதாரணத்தையும் வழங்கி சேமிப்பகத்தை உருவாக்கி, சரிபார்ப்பு சேவையுடன் இணைக்கவும்:

```moonbit
// Valkey கிளையண்ட் அல்லது Peer கிளையண்டைப் பயன்படுத்தி சேமிப்பகத்தை உருவாக்கவும் (இயல்புநிலைக் குறிப்பெயர் "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## இடைமுக விளக்கம்

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` அடிப்படையிலான சரிபார்ப்பு சேமிப்பகத்தை உருவாக்குகிறது; இயல்புநிலைக் குறிப்பெயர் `"cap:"`
- `Store::put(seed, ttl_s~)`: சரிபார்க்க வேண்டிய விதையை `SET <prefix><hex_seed> 1 EX <ttl_s>` மூலம் எழுதுகிறது
- `Store::del(seed)`: `DEL <prefix><hex_seed>` மூலம் விதையை நுகர்ந்து, அது இருந்ததா என்பதைத் திருப்பி அளிக்கிறது; அடிப்படைப் பரிமாற்ற அல்லது புரோட்டோகால் பிழைகள் அனைத்தும் `StoreError`-ஆக மாற்றப்படுகின்றன
