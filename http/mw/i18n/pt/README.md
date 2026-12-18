# http/mw

Biblioteca genérica de middlewares HTTP baseada na interface `Layer` de [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), com suporte simultâneo aos alvos Native, Wasm-GC, Wasm e JS.

Inclui controle de limite do corpo da requisição, pré-verificação CORS com injeção de cabeçalhos de resposta, análise do IP real do cliente em cadeias de proxies confiáveis e logs de rastreamento de requisições; pode ser combinada diretamente via `Router::layer`.

## Exemplo de uso

```moonbit
// Monte os middlewares de limite do corpo, CORS, IP real e logs de rastreamento na ordem de dentro para fora
let app = @srv.Router()
  .post("/echo", (req, sink) => {
    let body = req.body.read_all(max_len=1024)
    @srv.send_bytes(sink, @base.STATUS_OK, "text/plain", body)
  })
  .layer(@mw.BodyLimit(64 * 1024))
  .layer(
    @mw.Cors()
      .with_origin(Fixed(["https://app.example"]))
      .with_credential(true),
  )
  .layer(@mw.RealIp().with_trusted_proxies(["10.0.0.1", "10.0.0.2"]))
  .layer(
    @mw.TraceLog(on_log=rec => {
      // Obtenha o endereço do cliente analisado pelo RealIp e o tempo de execução
      ignore((rec.meth, rec.path, rec.status, rec.peer_ip, rec.duration_ms))
    }),
  )

// Leia o IP real do cliente já analisado dentro da função de processamento de negócio
let client_ip_svc = @srv.FnService((req, sink) => {
  @srv.send_text(sink, @base.STATUS_OK, @mw.real_ip_of(req))
})
```

## Descrição das interfaces

### Limite do corpo e CORS

- `BodyLimit(max_bytes)`: intercepta corpos de requisição que excedem o limite de bytes (verifica o `Content-Length` e encapsula a leitura em fluxo) e retorna automaticamente `413` quando nenhum cabeçalho de resposta foi enviado
- `Cors()` e `CorsOrigin`: lidam com requisições de pré-verificação `OPTIONS` e injetam `Access-Control-Allow-*` e `Vary: Origin`; oferecem `with_origin(Any | Fixed(list))`, `with_credential(bool)`, `with_methods(s)`, `with_headers(s)` e `with_max_age(sec)`

### Análise do endereço real e logs de rastreamento

- `RealIp()`: por padrão ignora cabeçalhos de encaminhamento; é possível chamar `trusted()` para confiar nos cabeçalhos de proxy, ou usar `with_trusted_proxies(proxies)` para limitar os IPs de proxies confiáveis e analisar o `X-Forwarded-For` da direita para a esquerda a fim de evitar falsificações
- `real_ip_key` / `real_ip_of(req)`: armazena ou recupera o IP do cliente analisado em `Request.attrs`; quando não ativado, recorre a `req.peer_ip`
- `TraceLog(on_log?)` e `TraceRecord`: ao final da requisição, coletam `meth`, `path`, `status`, `peer_ip` e `duration_ms` e invocam o callback `on_log`

O middleware de compressão Zstandard está em [http/compress](https://github.com/anydb-run/api/tree/main/http/compress); o código-fonte e os testes estão em [http/mw](https://github.com/anydb-run/api/tree/main/http/mw).
