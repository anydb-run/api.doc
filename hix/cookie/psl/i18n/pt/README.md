# hix/cookie/psl

Resolução de domínios registráveis com base em listas de sufixos públicos e extensão de política de domínio de cookies.

Com base em uma biblioteca de regras integrada, remove sufixos públicos de múltiplos níveis e valida portas e caracteres inválidos, fornecendo a [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) a política `CookieDomain` de compartilhamento automático de cookies entre subdomínios.

## Exemplo de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extrai automaticamente o domínio registrável da requisição e compartilha o cookie do dispositivo:

```moonbit
// Define automaticamente o Cookie Domain de api.example.com.cn como example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Resolve e valida individualmente o domínio registrável
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Documentação da interface

- `auto_tld()`: retorna a política `@cookie.CookieDomain` com o eTLD+1 calculado dinamicamente com base no domínio da requisição; em caso de domínio de rótulo único, IP ou sufixo público puro, reverte para Host-Only
- `fixed(domain)`: valida se a entrada é um domínio registrável legítimo e não um sufixo público; se aprovado, constrói um `@cookie.CookieDomain` fixo; caso contrário, lança `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: resolve o eTLD+1 correspondente ao nome de host normalizado (removendo porta, ponto final e convertendo para minúsculas); se a entrada for um IP, localhost, sufixo público puro ou sintaticamente inválido, retorna `None`
