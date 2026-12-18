# hix/captcha

Middleware de captcha de seleção para o servidor RPC `hix` e encapsulamento do protocolo de linha.

Após a montagem do middleware de roteamento HTTP, processa automaticamente a entrega de questões em `POST /captcha` e, quando a função de tratamento RPC invoca `extract_captcha`, decodifica as coordenadas de clique do usuário a partir da carga útil expandida de requisições em lote, chama a verificação subjacente e, em caso de falha ou ausência, entrega automaticamente uma nova questão e um frame de estado `Captcha`.

O motor subjacente de captcha de partículas está em [captcha](https://github.com/anydb-run/api/tree/main/captcha); o armazenamento de sementes sem estado baseado em Valkey/Redis está em [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Exemplo de uso

Importar em `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montar o middleware de captcha e extrair a verificação nos endpoints RPC protegidos:

```moonbit
// Inicializar a instância subjacente de captcha e montar o middleware (escuta por padrão em POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Chamar o extrator dentro da interface RPC que requer verificação humano-máquina
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Documentação da interface

### Middleware e extrator

- `DEFAULT_CAPTCHA_PATH`: caminho padrão do roteador para geração de desafios `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: tamanho máximo permitido em bytes para a carga útil expandida da resposta de clique
- `CaptchaLayer(cap, path?)`: implementa `@srv.Layer`, intercepta `POST <path>`, retorna um desafio codificado em `icode` e define `Cache-Control: no-store`, além de injetar o backend de verificação para o RPC subsequente
- `Captcha()`: tipo de marcador para indicação de captcha aprovado
- `extract_captcha(ctx)`: decodifica a resposta de clique a partir de `ctx.captcha_answer()` e a verifica (apenas uma vez por lote); se ausente ou falhar na verificação, gera um novo desafio e lança um `Status(Captcha, ...)` com a carga útil codificada

### Auxiliar de protocolo de linha e codificação

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: tipo de envoltório para sementes de captcha de comprimento fixo de 16 bytes
- `WireKind` / `WireRound` / `WireChallenge`: structs do protocolo de linha de desafio alinhadas com o `Captcha.hix` do frontend, compatíveis com `icode_encode()` e `icode_decode(bytes, limit?)`
- `ClickAnswer`: estrutura da resposta enviada pelo frontend, contendo `seed` e um array de coordenadas `clicks`
- `encode_challenge(ch)`: converte `@captcha.Challenge` para `WireChallenge` e o codifica em bytes
- `decode_click_answer(bytes)`: decodifica a resposta do cliente e retorna `(seed, Array[@captcha.Click])`
