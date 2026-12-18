# hix/wire

`hix` Definizione del protocollo binario di linea RPC e libreria per la codifica/decodifica di frame con zero-copy.

Definisce il formato di linea per le richieste batch del client `CallLi` (codificate con `icode`) e per i frame di risposta in streaming del server `Frame`; include la codifica/decodifica di interi senza segno a lunghezza variabile LEB128, la mappatura delle enumerazioni di stato e la validazione dei confini di elaborazione batch.

Per l'implementazione della pianificazione a runtime, si veda [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Esempio di utilizzo

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Costruire la validazione delle richieste batch e codificare/decodificare i frame di risposta:

```moonbit
// Costruire una chiamata batch con dati estesi e validarne i confini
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

// Codificare e scorrere in streaming i frame di risposta
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Descrizione delle interfacce

### Richieste batch ed estensioni

- `CallLi(id_li, func_li, arg_li, extra_li?)`: descrive le chiamate batch trasportate in una singola richiesta HTTP; supporta la validazione della correttezza dei parametri tramite `icode_encode()`, `icode_decode(bytes, limit?)` e `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: payload estensivo allegato all'intero batch di richieste; i campi sono `kind` e `data`
- `ExtraKind`: enumerazione dei tipi di estensione; attualmente fornisce `CaptchaAnswer` e il metodo di conversione `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: costante byte per il tipo di estensione con la risposta al captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: rispettivamente il limite predefinito per le chiamate in un batch, il limite massimo di lunghezza di un singolo parametro e il limite massimo per il corpo totale della richiesta

### Frame di risposta e macchina a stati

- `Frame(call_id, state, payload)`: struttura di un singolo frame di risposta RPC, nel formato `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: codifica in `Bytes` o aggiunge direttamente i dati a `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: decodifica un singolo frame a partire dall'offset specificato o restituisce uno slice del payload con zero-copy; restituisce la posizione di offset del frame successivo
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: decodifica tutti i frame di risposta oppure li scorre chiamando una callback per ogni frame (l'iterazione termina anticipatamente se la callback restituisce `false`)
- `State`: enumerazione degli stati dei frame, che include `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; fornisce `to_byte()`, `from_byte(b)` e `is_terminal()`
- `FrameError`: tipo di errore durante la decodifica di un frame; include `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` e `message()`
