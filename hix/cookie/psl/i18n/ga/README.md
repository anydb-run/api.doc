# hix/cookie/psl

Anailís ar dhomhainí in-achainithe bunaithe ar liosta foirí phoiblí agus leathnú ar bheartais domhainí chun baint úsáide as fianáin.

Baintear foirí phoiblí illeibhéalacha de réir leabharlainn bhunúsacha rialacha agus seiceáiltear portanna agus carachtair neamhdhleathacha; soláthraítear don [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) beartas `CookieDomain` a roinneann fianáin go huathoibríoch thar fho-dhomhainí.

## Sampla úsáide

Isteach in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Tarraingítear an domhan in-achainithe ón iarratas go huathoibríoch agus roinntear fianáin an ghléise:

```moonbit
// Socraíonn Cookie Domain api.example.com.cn go example.com.cn go huathoibríoch
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Déan an domhan in-achainithe a pharsáil agus a sheiceáil ar leithligh
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Míniú ar na comhéadain

- `auto_tld()`: Tugann sé ar ais beartas `@cookie.CookieDomain` a ríomhtar go dinimiciúil mar eTLD+1 de réir domhan an iarratais; má bhíonn domhan aon-leibhil, seoladh IP nó foir phoiblí amháin ann, téann sé ar ais go Host-Only
- `fixed(domain)`: Seiceálann sé an bhfuil an t-ionchur ina dhomhan in-achainithe dleathach nach foir phoiblí é; má théann sé trí sheiceáil, cruthaítear `@cookie.CookieDomain` seasta, agus murach sin, scaoiltear `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Parsálann sé eTLD+1 a fhreagraíonn don t-ainm óstáin chaighdeánaithe (port agus ponc deiridh bainte, agus i litreacha beaga); má bhíonn an t-ionchur ina IP, localhost, foir phoiblí amháin nó neamhdhleathach ó thaobh na sintíse de, tugtar `None` ar ais
