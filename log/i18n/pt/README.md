# log

Biblioteca de logs estruturados multiplataforma (com suporte a `native`, `wasm`, `wasm-gc` e `js`), sem dependências de pacotes internos, com durações sempre em milissegundos e uma casa decimal (como `ms=0.3`), suporte a filtragem por escopo de módulo, elevação automática para alerta de requisições/consultas lentas e integração perfeita com HTTP, RPC `hix`, PostgreSQL e Valkey.

## Recursos principais

- **Saída segura multiplataforma**: `native`/`js` gravam por padrão na saída padrão; `wasm`/`wasm-gc` usam por padrão uma implementação vazia (evitando introduzir a importação `spectest`); no Cloudflare Workers, o [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) monta automaticamente `console.debug`/`log`/`warn`/`error` do host.
- **Formato unificado de duração (ms, com uma casa decimal)**: com `@exec.now_us()` e `@log.us_to_ms(...)`, são coletadas durações monotônicas com resolução de microssegundos; `@log.ms` e `format_ms` as renderizam de forma uniforme como valores em milissegundos com uma casa decimal (como `ms=0.3` e `ms=12.0`).
- **Suporte a dois formatos**: `Text` legível por humanos (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) e `Json` de linha única (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Níveis por escopo e limites de lentidão**: suporte ao `Level` global (`Debug` / `Info` / `Warn` / `Error` / `Off`), controle por escopo com `set_scope_level` e configuração via `set_slow_ms` ou variáveis de ambiente (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Instrumentação automática de ponta a ponta**:
  - **HTTP**: `@mw.TraceLog::with_log()` registra automaticamente, no escopo `[http]`, o método da requisição (`GET`/`PUT`/`POST` etc.), o caminho, a query string, o código de status, `ok`, o IP do cliente e a duração `ms`.
  - **RPC `hix`**: `@core.RpcConfig::default().with_log()`, em conjunto com `hix/gen`, registra automaticamente, no escopo `[rpc]`, o nome da função, o ID da chamada, os parâmetros da requisição decodificados (`#derive(Debug)`), o status e o código de status da resposta, erros de negócio, `ok` e a duração `ms`.
  - **PostgreSQL**: `@pg` registra automaticamente, no escopo `[pg]`, o nó, o nome do banco de dados, o SQL, a lista de parâmetros, `ok`, erros e a duração `ms`.
  - **Valkey**: `@vk` registra automaticamente, no escopo `[vk]`, o nó, o resumo do comando ou do pipeline e os parâmetros (mascarando automaticamente as senhas de `AUTH` e `HELLO ... AUTH` como `"***"`), além de `ok`, erros e a duração `ms`.

## Início rápido

```moonbit
// Inicialização via código (o nível padrão é Off, para não afetar testes e benchmarks)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Ou inicialização a partir de variáveis de ambiente (por exemplo, LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
