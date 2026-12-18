# hix/cookie/psl

പൊതു സഫിക്സ് ലിസ്റ്റിനെ അടിസ്ഥാനമാക്കിയുള്ള രജിസ്റ്റർ ചെയ്യാവുന്ന ഡൊമെയ്ൻ പരിഹാരവും Cookie ഡൊമെയ്ൻ നയ വികസനവും.

അകത്തെ ഉൾക്കൊള്ളിച്ച നിയമസമാഹാരം ഉപയോഗിച്ച് ബഹുതല പൊതു സഫിക്സുകൾ നീക്കം ചെയ്യുകയും പോർട്ടും നിയമവിരുദ്ധ അക്ഷരങ്ങളും പരിശോധിക്കുകയും ചെയ്യുന്നു; [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)-യ്ക്കായി ഉപഡൊമെയ്നുകൾക്കു പുറമേ Cookie സ്വയമേവ പങ്കിടുന്ന `CookieDomain` നയം നൽകുന്നു.

## ഉപയോഗദൃഷ്ടാന്തം

`moon.pkg`-ൽ ഇത് ഉൾപ്പെടുത്തുക:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

അഭ്യർത്ഥനയിലെ രജിസ്റ്റർ ചെയ്യാവുന്ന ഡൊമെയ്ൻ സ്വയമേവ വേർതിരിച്ചെടുത്ത് ഉപകരണ Cookie പങ്കിടുക:

```moonbit
// api.example.com.cn-ന്റെ Cookie Domain സ്വയമേവ example.com.cn ആയി സജ്ജീകരിക്കുന്നു
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// രജിസ്റ്റർ ചെയ്യാവുന്ന ഡൊമെയ്ൻ വേർതിരിച്ച് പരിശോധിക്കുന്നു
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ഇന്റർഫേസ് വിശദീകരണം

- `auto_tld()`：അഭ്യർത്ഥനയിലെ ഡൊമെയ്ൻ അനുസരിച്ച് രജിസ്റ്റർ ചെയ്യാവുന്ന ഡൊമെയ്ൻ eTLD+1 സൈദ്ധാന്തികമായി കണക്കാക്കി `@cookie.CookieDomain` നയം തിരികെ നൽകുന്നു; ഏക-ടാഗ് ഡൊമെയ്ൻ, IP അല്ലെങ്കിൽ വെറും പൊതു സഫിക്സ് എന്നിവ കണ്ടെത്തിയാൽ Host-Only നയത്തിലേക്ക് തിരിച്ചുപോകുന്നു
- `fixed(domain)`：നൽകിയ മൂല്യം നിയമാനുസൃതവും പൊതു സഫിക്സ് അല്ലാത്തതുമായ രജിസ്റ്റർ ചെയ്യാവുന്ന ഡൊമെയ്നാണോ എന്ന് പരിശോധിക്കുന്നു; അനുമതി ലഭിച്ചാൽ സ്ഥിരമായ `@cookie.CookieDomain` രൂപപ്പെടുത്തുന്നു, അല്ലെങ്കിൽ `@cookie.CookieError::BadDomain` പുറപ്പെടുവിക്കുന്നു
- `registrable_domain(host)`：സാധാരണീകരിച്ച ഹോസ്റ്റ് പേരിന്റെ (പോർട്ടും അവസാനത്തെ പുള്ളിയും നീക്കി ചെറിയ അക്ഷരങ്ങളാക്കിയതിന്റെ) eTLD+1 പരിഹരിച്ച് തിരികെ നൽകുന്നു; നൽകിയ മൂല്യം IP, localhost, വെറും പൊതു സഫിക്സ് അല്ലെങ്കിൽ നിയമവിരുദ്ധമായ ഘടനയുള്ളതാണെങ്കിൽ `None` തിരികെ നൽകുന്നു
