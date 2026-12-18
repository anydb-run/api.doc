# hix/cookie/psl

Registruojamų domenų analizė ir slapukų domenų politikos plėtra, grindžiama viešųjų galūnių sąrašu.

Remiantis integruotų taisyklių biblioteka, pašalinamos daugiasluoksnės viešosios galūnės, tikrinami uostai ir neleistini simboliai, o [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) suteikiama `CookieDomain` strategija, automatiškai bendrinanti slapukus tarp subdomenų.

## Naudojimo pavyzdys

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automatiškai išskirkite užklausos registruojamą domeną ir bendrinkite įrenginio slapukus:

```moonbit
// Automatiškai nustato api.example.com.cn slapuko domeną į example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Atskirai analizuoja ir patikrina registruojamą domeną
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Sąsajos aprašymas

- `auto_tld()`: grąžina pagal užklausos domeną dinamiškai apskaičiuotą registruojamo domeno eTLD+1 `@cookie.CookieDomain` strategiją; susidūrus su vieno žymens domenu, IP adresu arba vien viešąja galūne, grįžtama prie Host-Only
- `fixed(domain)`: patikrina, ar įvestis yra teisėtas ir ne viešąja galūne nesibaigiantis registruojamas domenas; sėkmingai patikrinus sukuriamas fiksuotas `@cookie.CookieDomain`, antraip išmetama `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: analizuoja normalizuoto hosto pavadinimo (pašalintas uostas, galinis taškas ir konvertuota į mažąsias raides) atitinkamą eTLD+1; jei įvestis yra IP adresas, localhost, vien viešoji galūnė arba neteisingos sintaksės, grąžinama `None`
