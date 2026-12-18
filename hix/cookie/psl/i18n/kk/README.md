# hix/cookie/psl

Жалпы домендер тізімі негізінде тіркелуге болатын домендерді талдау және Cookie домені саясатын кеңейту.

Ішкі ережелер кітапханасы арқылы көп деңгейлі жалпы домендерді алып тастап, порт пен заңсыз таңбаларды тексеріп, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) жобасына субдомендер арасында Cookie деректерін автоматты түрде бөлісетін `CookieDomain` саясатын ұсынады.

## Қолдану мысалы

`moon.pkg` файлына енгізу:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Сұраудағы тіркелуге болатын доменді автоматты түрде анықтап, құрылғының Cookie деректерін бөлісу:

```moonbit
// api.example.com.cn домены үшін Cookie Domain мәнін автоматты түрде example.com.cn деп белгілейді
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Тіркелуге болатын доменді жеке талдап, тексереді
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Интерфейс сипаттамасы

- `auto_tld()`：Сұраудағы доменге сәйкес тіркелуге болатын доменді — eTLD+1-ді динамикалық есептеп, `@cookie.CookieDomain` саясатын қайтарады; бір таңбалы домен, IP немесе таза жалпы домен кездессе, Host-Only режиміне ауысады
- `fixed(domain)`：Кіріс деректің заңды әрі жалпы домен болып табылмайтын тіркелуге болатын домен екенін тексереді; тексеруден өтсе, тұрақты `@cookie.CookieDomain` құрайды, әйтпесе `@cookie.CookieError::BadDomain` қатесін тастайды
- `registrable_domain(host)`：Стандартталған хост атауының (портты және соңғы нүктені алып тастап, кіші әріптерге ауыстырғаннан кейін) сәйкес eTLD+1 мәнін талдайды; кіріс дерек IP, localhost, таза жалпы домен немесе синтаксисі қате болса, `None` қайтарады
