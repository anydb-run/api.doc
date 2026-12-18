# demo/cf

Exemplo de backend baseado em [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) que executa interfaces de RPC binária e de captcha em Cloudflare Workers Wasm-GC e sonda nós PostgreSQL e Valkey por meio de `cloudflare:sockets` (não hospeda arquivos estáticos).

As requisições dinâmicas entram em co-rrotinas do MoonBit por meio de uma ponte de callback não-JSPI, implementando roteamento de negócios consistente com a entrada nativa e failover multi-nó.

Para a integração do frontend (ex.: `Captcha.hix`), execute `bun dev` em `~/rs/any/webc`, em conjunto com `bun demo/cf/dev.js`, que por padrão escuta na porta `18762`.

## Arquitetura e reutilização

- Biblioteca de adaptação de sondas multi-alvo [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): encapsula a análise de `PG_URL` e `VK_URL` e a lógica de sondagem de múltiplos nós, sendo compartilhada entre este exemplo e [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Camada de integração do ponto de entrada [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): na inicialização do módulo, registra `@cf_sock.init_cf_sockets()`, `@demo_db.register()` e a fábrica de roteamento, além de exportar `cf_on` e `http_start` para o hospedeiro
- Entrada da ponte de soquetes [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): acopla `cloudflare:sockets` sobre a ponte HTTP pura; [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) reencaminha diretamente as requisições para a camada de ponte
- Scripts comuns e utilitários de teste: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) cuida da codificação e decodificação de quadros binários e da análise de identificadores de função; [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) monta o diretório de execução do `workerd`; [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) fornece serviços simulados localmente

## Otimização de desempenho e tamanho

- Instruções SIMD128 incorporadas: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) ativa [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) nos alvos `wasm` e `wasm-gc`, acelerando a recuperação de bytes em buffers por meio de instruções vetoriais `@simd`
- Predefinições unificadas de otimização: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) e [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) mantêm o conjunto de recursos compatíveis com o Cloudflare Workers, sendo ativados por padrão em [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) e [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)
- Redução de tamanho na publicação e equilíbrio com depuração: a compilação Release ativa `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` e `--strip-*` para remover seções de depuração; a compilação Debug usa `-O1 -g` para manter os símbolos de depuração; o script permite sobrescrever o nível de otimização com `--opt`
- Otimização de strings em tempo de vinculação: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) ativa `use-js-builtin-string` e `imported-string-constants`, reduzindo o tamanho da ponte de strings em conjunto com `wasm_esm_integration_builtins`

## Instruções de configuração

- Nome do Worker de destino: exporte `CF_NAME` em `demo/cf/conf/cf/CF.js` localmente ou substitua via variável de ambiente `CF_WORKER_NAME`; em caso de ausência de configuração, o sistema recorre a [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Credenciais da interface: exporte `CF_TOKEN` e `CF_ID` em `~/.config/token/cf.js`
- Detecção de banco de dados e cache: configure `PG_URL` e `VK_URL` em `demo/cf/conf/cf/env.js` ou em variáveis de ambiente. Múltiplos nós equivalentes devem ser separados por vírgula em inglês. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) os reconhecerá como `secret_text` para upload e vínculo

```sh
# Exemplo de string de conexão para múltiplos nós
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Execução e implantação

```sh
# Executa testes de ponta a ponta que cobrem demo/native e demo/cf (valida SIMD128, RPC, captcha e failover)
bun test ./demo/test.js

# Inicia o serviço de desenvolvimento workerd local (escuta por padrão em http://127.0.0.1:18762)
bun demo/cf/dev.js

# Compila os artefatos com os níveis de otimização Debug e Release, respectivamente
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Empacota e otimiza, faz upload e implanta no Cloudflare Workers, e executa a verificação online
bun demo/cf/dist.js
```
