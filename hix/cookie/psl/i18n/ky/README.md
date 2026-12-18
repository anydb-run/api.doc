# hix/cookie/psl

Жалпы суффикс тизмеси негизинде каттоого жарамдуу домендерди чечүү жана Cookie домен саясатын кеңейтүү.

Ички эрежелер базасы аркылуу көп деңгээлдүү жалпы суффикстерди алып салуу жана порттор менен мыйзамсыз символдорду текшерүү; [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) үчүн кычкылдомендер аркылуу Cookie'лерди автоматтуу бөлүшүү `CookieDomain` саясатын камсыз кылат

## Колдонуу үлгүсү

`moon.pkg` ичине киргизүү:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Суроонун каттоого жарамдуу доменин автоматтуу алып, жабдык Cookie'лерин бөлүшүү:

```moonbit
// api.example.com.cn үчүн Cookie Domain'ду example.com.cn деп автоматтуу коюу
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Каттоого жарамдуу доменди өзүнчө чечүү жана текшерүү
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Интерфейс көрсөтмөсү

- `auto_tld()`: суроодогу домен боюнча динамикалык каттоого жарамдуу домен (eTLD+1) эсептеген `@cookie.CookieDomain` саясатын кайтарат; бир этикеткалуу домен, IP же таза жалпы суффикс болсо Host-Only'гө кайрат
- `fixed(domain)`: киргизүү мыйзамдуу жана жалпы суффикс эмес каттоого жарамдуу домен экенин текшерет; ийги болсо туруктуу `@cookie.CookieDomain` түзөт, болбосо `@cookie.CookieError::BadDomain` чыгарат
- `registrable_domain(host)`: нормалдаштырылган ээ курагына (портту алып салуу, акыркы чекитти алып салуу жана кичине тамгаларга айландыруу) туура келген eTLD+1'ди чечет; киргизүү IP, localhost, таза жалпы суффикс же синтаксистик жактан мыйзамсыз болсо `None` кайтарат
