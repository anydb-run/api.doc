# demo/app

Pacote central de montagem de rotas para uma aplicação full-stack de exemplo multi-alvo, compatível com execução em Native e Cloudflare Workers.

Integra os serviços RPC `/todo` e `/probe` gerados pelo gerador de código, o endpoint de verificação de integridade `/health`, captcha por clique, cookies de dispositivo, limitação de tamanho do corpo da requisição, CORS, resolução de IP real e middlewares de log de rastreamento.

As definições de interfaces de exemplo estão em [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) e [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe); o código gerado está em [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Exemplo de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Construa o serviço de roteamento e anexe-o ao servidor HTTP hospedeiro:

```moonbit
// Construa a instância do serviço usando o armazenamento padrão de captcha em memória
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Ou passe explicitamente um armazenamento de captcha personalizado (por exemplo, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Execute os testes de integração de ponta a ponta para verificar a verificação de integridade, captcha, RPC em lote, streaming e interface de detecção:

```bash
moon test demo/app
```

## Descrição das interfaces

- `DEFAULT_BODY_LIMIT`: Limite máximo padrão do corpo da requisição em bytes, fixado em 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Constrói um `@srv.Service` completo usando o armazenamento de captcha em memória; se nenhum sal de comprimento válido for fornecido, um será gerado aleatoriamente
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Constrói o serviço de roteamento usando qualquer backend de armazenamento que implemente `@captcha.Store`, anexando sequencialmente a verificação de integridade, as rotas RPC geradas e `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: Redefine o estado do armazenamento de tarefas pendentes em memória do exemplo (usado para isolamento de testes)
