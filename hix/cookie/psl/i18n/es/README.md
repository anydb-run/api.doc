# hix/cookie/psl

Resolución de dominios registrables basada en la lista de sufijos públicos y extensión de la política de dominio de cookies.

Basado en una biblioteca de reglas integrada, elimina sufijos públicos multinivel y valida puertos y caracteres no permitidos, y proporciona para [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) una política `CookieDomain` de compartición automática de cookies entre subdominios.

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extraer automáticamente el dominio registrable de la solicitud y compartir las cookies del dispositivo:

```moonbit
// Establece automáticamente el Cookie Domain de api.example.com.cn como example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Resuelve y valida por separado el dominio registrable
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Descripción de las interfaces

- `auto_tld()`: devuelve una política `@cookie.CookieDomain` que calcula dinámicamente el eTLD+1 del dominio registrable según el dominio de la solicitud; ante dominios de una sola etiqueta, direcciones IP o sufijos públicos puros, vuelve a Host-Only
- `fixed(domain)`: comprueba si la entrada es un dominio registrable válido y que no sea un sufijo público; si lo es, construye un `@cookie.CookieDomain` fijo; de lo contrario, lanza `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: resuelve el eTLD+1 correspondiente al nombre de host normalizado (eliminando el puerto, el punto final y convirtiendo a minúsculas); si la entrada es una IP, localhost, un sufijo público puro o tiene una sintaxis inválida, devuelve `None`
