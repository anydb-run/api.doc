# hix/cookie

Middleware para emissão, renovação automática e extração assíncrona de identidade do usuário por meio de cookies de dispositivo sem estado (nome padrão `i`).

Cada identificador de dispositivo é uma string base64url de 26 caracteres, composta por um número aleatório criptográfico de 16 bytes e um código de 3 bytes com a contagem de dias desde a emissão. No primeiro acesso, um cookie duradouro com `HttpOnly` é emitido automaticamente; ao atingir o intervalo de renovação, ele é renovado automaticamente, e também é suportada a carga preguiçosa sob demanda do ID da sessão do usuário.

Se for necessário extrair automaticamente o eTLD+1, o domínio registrável, com base em uma lista de sufixos públicos para compartilhar cookies entre subdomínios, combine com [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Exemplo de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configure o middleware e extraia a identidade do dispositivo e do usuário na função de tratamento de RPC:

```moonbit
// Cria o middleware com um callback para consulta da identidade do usuário
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Retorna 0UL para visitantes; valores diferentes de zero indicam o ID do usuário logado
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Extraia conforme necessário na função de tratamento de RPC (o resultado é automaticamente armazenado em cache dentro do mesmo lote)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Documentação da interface

### Middleware e políticas de domínio

- `CookieI()`: Constrói o middleware padrão para cookies de dispositivo (nome `"i"`, domínio atual apenas, renovação padrão a cada 12 dias)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Constrói e anexa um callback assíncrono para resolução da identidade do usuário; o segundo também recebe `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Configura o nome do cookie, a política de domínio, o atributo `Secure` e se o `X-Forwarded-Host` deve ser considerado confiável
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Define o intervalo de renovação e a fonte de relógio
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Define ou substitui o resolvedor assíncrono de identidade do usuário em uma instância existente
- `CookieI::wrap(next)`: Implementa `@srv.Layer`, injetando o identificador do dispositivo e o callback de consulta nas propriedades da requisição e escrevendo `Set-Cookie` conforme necessário
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Define políticas de `Domain` do tipo Host-Only, domínio fixo ou resolução personalizada

### Extração de identidade e tipos de dados

- `extract_device(ctx)`: Extrai o `DeviceId` do lote atual; se o middleware não estiver anexado, gera temporariamente um novo identificador
- `extract_guest_uid(ctx)`: Chama o callback de consulta configurado para extrair o `GuestUid` (valor `0` para usuários não logados) e compartilha o cache do lote com `extract_uid`
- `extract_uid(ctx)`: Extrai o `Uid` do usuário logado; se a consulta retornar `0`, lança o erro de estado `NeedSignin`
- `DeviceId`: Fornece `to_bytes()`, `to_base64()` (chave de roteamento de 22 caracteres), `is_new()` e `is_renewed()`
- `Uid` / `GuestUid`: Tipos de empacotamento para identidade do usuário; obtenha o identificador `UInt64` por meio de `val()`
- `CookieError`: Erros de validação de configuração, incluindo `BadDomain`, `BadName` e `message()`

### Codificação e utilitários de constantes

- `b64url_encode(data)` / `b64url_decode(str)`: Codificação e decodificação base64url sem preenchimento
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Funções auxiliares para normalização e validação sintática de domínios
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Constantes para o nome padrão do cookie, o intervalo padrão de renovação em segundos, o número de bytes do identificador de dispositivo e o limite máximo de validade
