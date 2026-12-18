# hix/cookie/psl

Resolución de dominios rexistrables baseada na lista de sufixos comúns e ampliación da política de dominio para cookies.

Mediante unha biblioteca de regras integrada, elimina sufixos comúns de varios niveis e comproba o porto e os caracteres non permitidos, proporcionando a política `CookieDomain` para compartir automaticamente cookies entre subdominios en [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Exemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extraer automaticamente o dominio rexistrable da solicitude e compartir as cookies do dispositivo:

```moonbit
// Establece automaticamente o Cookie Domain de api.example.com.cn como example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Analiza e comproba por separado o dominio rexistrable
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Descrición das interfaces

- `auto_tld()`: devolve unha política `@cookie.CookieDomain` que calcula dinamicamente o eTLD+1 rexistrable a partir do dominio da solicitude; no caso de dominios dunha soa etiqueta, IPs ou sufixos comúns puros, volve a Host-Only
- `fixed(domain)`: comproba se a entrada é un dominio rexistrable válido que non sexa un sufixo común; se o é, constrúe un `@cookie.CookieDomain` fixo; en caso contrario, lanza `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: analiza o eTLD+1 correspondente ao nome de host normalizado (sen porto, sen o punto final e en minúsculas); se a entrada é unha IP, localhost, un sufixo común puro ou ten unha sintaxe inválida, devolve `None`
