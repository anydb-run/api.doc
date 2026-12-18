# hix/cookie/psl

பொதுப் பின்னிணைப்புப் பட்டியலை அடிப்படையாகக் கொண்ட பதிவுசெய்யக்கூடிய டொமைன் பகுப்பாய்வு மற்றும் Cookie டொமைன் கொள்கை விரிவாக்கம்.

உள்ளமைக்கப்பட்ட விதித் தளத்தை அடிப்படையாகக் கொண்டு பலநிலைப் பொதுப் பின்னிணைப்புகளை நீக்கி, துறை மற்றும் சட்டவிரோத எழுத்துகளைச் சரிபார்த்து, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) க்கு பல உடைப்பிரிவுகளுக்கு இடையே Cookie-களைத் தானாகப் பகிரும் `CookieDomain` கொள்கையை வழங்குகிறது.

## பயன்பாட்டு எடுத்துக்காட்டு

`moon.pkg` இல் இவ்வாறு இணைக்கவும்:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

கோரிக்கையின் பதிவுசெய்யக்கூடிய டொமைனைத் தானாகப் பிரித்தெடுத்து, சாதன Cookie-ஐப் பகிரவும்:

```moonbit
// api.example.com.cn-இன் Cookie Domain-ஐத் தானாக example.com.cn ஆக அமைக்கும்
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// பதிவுசெய்யக்கூடிய டொமைனைத் தனியாகப் பகுப்பாய்வு செய்து சரிபார்க்கும்
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## இடைமுக விளக்கம்

- `auto_tld()`：கோரிக்கை டொமைனின் அடிப்படையில் பதிவுசெய்யக்கூடிய டொமைன் eTLD+1-ஐ இயங்குநிலையில் கணக்கிட்டு, `@cookie.CookieDomain` கொள்கையைத் திருப்பி அளிக்கும்; ஒற்றைக் குறிப்புடைய டொமைன், IP அல்லது வெறும் பொதுப் பின்னிணைப்பு கண்டால் Host-Only-க்கு மாறும்
- `fixed(domain)`：உள்ளீடு சட்டபூர்வமானதும் பொதுப் பின்னிணைப்பு அல்லாத பதிவுசெய்யக்கூடிய டொமைனா என்பதைச் சரிபார்த்து, சரிபார்ப்பு வெற்றிபெற்றால் நிலையான `@cookie.CookieDomain`-ஐ உருவாக்கும்; இல்லையெனில் `@cookie.CookieError::BadDomain`-ஐப் புறப்படுத்தும்
- `registrable_domain(host)`：தரம்படுத்தப்பட்ட மேசபெயரின் (துறை மற்றும் இறுதிப் புள்ளி நீக்கப்பட்டு, சிறிய எழுத்துகளாக மாற்றப்பட்ட) eTLD+1-ஐப் பகுப்பாய்வு செய்து திருப்பி அளிக்கும்; உள்ளீடு IP, localhost, வெறும் பொதுப் பின்னிணைப்பு அல்லது சொற்கூறுப் பிழையுள்ளதாக இருந்தால் `None`-ஐத் திருப்பி அளிக்கும்
