# hix/wire

Definição do protocolo de linha binária RPC `hix` e biblioteca de codificação/decodificação de frames com zero-copy.

Define o formato de linha para requisições em lote do cliente `CallLi` (codificadas com `icode`) e frames de resposta em streaming do servidor `Frame`, com codificação/decodificação integrada de inteiros sem sinal de comprimento variável LEB128, mapeamento de enumerações de estado e verificação de limites de lote.

A implementação do agendamento em tempo de execução está em [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Exemplo de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Construa a verificação de requisições em lote e codifique/decodifique os frames de resposta:

```moonbit
// Construa uma chamada em lote com dados estendidos e verifique os limites
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// Codifique e percorra os frames de resposta em streaming
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Documentação da interface

### Requisições em lote e extensões

- `CallLi(id_li, func_li, arg_li, extra_li?)`: descrição de chamadas em lote transportadas em uma única requisição HTTP, com verificação de validade dos parâmetros por meio de `icode_encode()`, `icode_decode(bytes, limit?)` e `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: carga útil estendida anexada a todo o lote de requisições, com os campos `kind` e `data`.
- `ExtraKind`: enumeração de tipos de extensão, que atualmente inclui `CaptchaAnswer` e o método de conversão `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: constante de byte para o tipo de extensão de resposta de captcha.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: limites padrão para chamadas por lote, comprimento máximo de parâmetro e tamanho máximo do corpo da requisição.

### Frames de resposta e máquina de estados

- `Frame(call_id, state, payload)`: estrutura de um frame de resposta RPC, no formato `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: codifica para `Bytes` ou anexa diretamente a `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: decodifica um único frame a partir de um deslocamento especificado ou um slice de carga útil com zero-copy, retornando o deslocamento do próximo frame.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: decodifica todos os frames de resposta ou percorre-os com um callback por frame (a iteração é interrompida se o callback retornar `false`).
- `State`: enumeração de estados do frame, incluindo `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` e `MiddlewareErr`, com os métodos `to_byte()`, `from_byte(b)` e `is_terminal()`.
- `FrameError`: tipo de erro de decodificação de frame, incluindo `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` e `message()`.
