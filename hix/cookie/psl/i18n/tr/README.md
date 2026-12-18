# hix/cookie/psl

Halka Açık Suffix Listesi'ne dayalı kayıtlı alan adı çözümlemesi ve Cookie alan adı politikası genişletmesi.

Yerleşik kural kümesine dayanarak çok seviyeli halka açık suffixleri ayıklama ve port ile yasa dışı karakterleri doğrulama; [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) için alt alan adları arasında otomatik Cookie paylaşımı sunan `CookieDomain` politikası.

## Kullanım Örneği

`moon.pkg` içine dahil edin:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

İsteğin kayıtlı alan adını otomatik çıkarın ve cihaz Cookie'lerini paylaşın:

```moonbit
// api.example.com.cn Cookie Domain değerini otomatik olarak example.com.cn yap
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Kayıtlı alan adını ayrı çözümleyip doğrula
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Arayüz Açıklaması

- `auto_tld()`: İstek alan adına göre dinamik olarak kayıtlı alan adı eTLD+1'i hesaplayan `@cookie.CookieDomain` politikasını döndürür; tek etiketli alan adı, IP veya saf halka açık ek durumunda Host-Only'a düşer
- `fixed(domain)`: Girdinin yasal ve halka açık ek olmayan bir kayıtlı alan adı olup olmadığını doğrular; geçerliyse sabit bir `@cookie.CookieDomain` oluşturur, değilse `@cookie.CookieError::BadDomain` fırlatır
- `registrable_domain(host)`: Normalize edilmiş ana makine adı (port ve sonda nokta kaldırılır, küçük harfe çevrilir) için eTLD+1'i çözer; girdi IP, localhost, saf halka açık ek veya sözdizimi geçersizse `None` döner
