# hix/cookie/psl

Analizo de registreblaj domajnoj surbaze de la publika sufiksa listo kaj etendo de la politiko pri domajnoj por kuketoj.

Surbaze de enkonstruita regulbibliotoko, ĝi forigas plurnivelajn publikajn sufiksojn kaj kontrolas havenojn kaj kontraŭleĝajn signojn, provizante por [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) politikon `CookieDomain`, kiu aŭtomate kunhavas kuketojn trans subdomajnoj.

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Aŭtomate eltiru la registreblan domajnon de la peto kaj kunhavu la kuketojn de la aparato:

```moonbit
// Aŭtomate starigu la Cookie Domain de api.example.com.cn kiel example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Analizu kaj kontrolu aparte la registreblan domajnon
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Priskribo de la interfacoj

- `auto_tld()`: returnas politikon `@cookie.CookieDomain`, kiu dinamike kalkulas eTLD+1 de la registrebla domajno laŭ la domajno de la peto; renkontinte unu-etikedan domajnon, IP-adreson aŭ puran publikan sufikson, ĝi revenas al Host-Only
- `fixed(domain)`: kontrolas, ĉu la enigaĵo estas valida registrebla domajno, kiu ne estas publika sufikso; se ĝi trapasas la kontrolon, ĝi konstruas fiksan `@cookie.CookieDomain`, alie ĝi ĵetas `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: analizas eTLD+1 respondan al la normaligita hostnomo (sen haveno, sen fina punkto kaj minuskle); se la enigaĵo estas IP-adreso, localhost, pura publika sufikso aŭ sintakse malvalida, ĝi returnas `None`
