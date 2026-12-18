# hix/core

O tempo de execução central do RPC do lado do servidor `hix`, responsável por decodificar solicitações em lote, agendar chamadas concorrentes e gravar as respostas em fluxo na ordem de conclusão.

Coordena a gravação de `Set-Cookie` e dos cabeçalhos de resposta por meio de uma barreira de escrita nos cabeçalhos; reutiliza, por meio de um cache de contexto de lote, resultados de extração assíncrona como identidade e códigos de verificação dentro do mesmo lote; e cancela automaticamente tarefas não concluídas quando o cliente se desconecta ou ocorre um tempo limite.

A definição do protocolo de comunicação online está em [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), e a base do serviço HTTP está em [http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## Exemplo de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implemente `RpcHandler` e anexe-o como um serviço HTTP:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // Múltiplas chamadas dentro do mesmo lote compartilham o mesmo resultado do extrator
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Após declarar writes_head, é possível gravar com segurança os cabeçalhos de resposta e os cookies
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// Anexe ao roteador e configure os parâmetros de processamento em lote
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Documentação da interface

### Agendamento e configuração do serviço

- `RpcHandler`: característica de distribuição de endpoints do lado do servidor, incluindo `func_meta(func_id)` e a chamada assíncrona `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: metadados estáticos de agendamento de funções, contendo os campos `is_stream`, `writes_head` e `name`; valores padrão podem ser criados com `FuncMeta::default()`
- `RpcConfig`: configurações de limite de lote e tempo limite, incluindo `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` e `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: calcula o limite máximo de bytes do corpo da solicitação, incluindo a sobrecarga de metadados
- `RpcService(handler, cfg?)`: encapsula `RpcHandler` como um `@srv.Service`, recebe solicitações em lote no método `PUT` e retorna os frames em fluxo
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: tempo limite padrão, em milissegundos, para a espera da barreira de escrita dos cabeçalhos de resposta

### Contexto de lote e extrator

- `Ctx(req, extra_li?, resp_headers?)`: contexto de execução compartilhado por uma única solicitação HTTP em lote
- `Ctx::extract(key, loader)`: executa `loader` apenas uma vez dentro do mesmo lote, com base na chave tipada `ExtKey[T]`, e armazena em cache o resultado ou o erro
- `ExtKey()`: aloca uma chave de tipo globalmente única para extratores de lote
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: leem os cabeçalhos da solicitação subjacente, o domínio, o IP do cliente resolvido, os atributos da solicitação e as variáveis de ambiente
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: leem, por meio de bytes de tipo, a carga útil de extensão do lote ou a resposta do captcha
- `Ctx::resp_headers()`: obtém o conjunto de cabeçalhos de resposta que serão enviados após a liberação da barreira de escrita
- `ClientIp` / `extract_client_ip(ctx)`: extrai o IP do cliente, após processamento por `@mw.RealIp` ou resolução do endereço do par; `to_string()` converte-o para uma string
- `SetHeader(ctx)`: fornece `set(name, value)` e `append(name, value)` para gravar cabeçalhos de resposta
- `SetCookie(ctx)`: fornece `set(attr)`, `set_max(name, value, domain?)` e `del(name, domain?)` para gravar `Set-Cookie`

### Frames de resposta e envio em fluxo

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: enviam um frame de estado de sucesso e o valor de retorno codificado em `icode`
- `FrameTx::send_err(err)`: envia um frame de erro de negócio e o valor de erro codificado em `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: enviam um frame de estado de protocolo especificado e liberam automaticamente a barreira de escrita
- `FrameTx::release_head()` / `FrameTx::is_closed()`: liberam manualmente a barreira de escrita ou verificam se o cliente já se desconectou
- `StreamTx(tx)`: encapsula `FrameTx` como um remetente de fluxo do lado do servidor, fornecendo `send(item)`, `send_raw(payload)` e `is_closed()`
- `StatusError`: exceção de estado lançada por extratores ou lógica auxiliar, contendo `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` e `message()`
