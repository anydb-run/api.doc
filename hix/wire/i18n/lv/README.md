# hix/wire

`hix` RPC binārās saites protokola definīcija un bezkopēšanas kadru kodēšanas/dekodēšanas bibliotēka.

Definē klienta masveida pieprasījuma `CallLi` (`icode` kodējums) un servera straumētā atbildes kadra `Frame` saites formātu; iekļauts bezzvju mainīgā garuma veselo skaitļu LEB128 kodēšana un dekodēšana, stāvokļu uzskaitījumu kartēšana un masveida darījumu robežu validācija.

Izpildlaika plānošanas implementācija skat. [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Lietošanas piemērs

Ievediet `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Izveidojiet masveida pieprasījumu, validējiet un kodējiet/dekodējiet atbildes kadrus:

```moonbit
// Izveidojiet masveida izsaukumu ar papildu datiem un validējiet robežas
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

// Kodējiet un straumēti pārskatiet atbildes kadrus
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Saskarnes apraksts

### Masveida pieprasījumi un papildu dati

- `CallLi(id_li, func_li, arg_li, extra_li?)`: viena HTTP pieprasījuma ietvertā masveida izsaukumu apraksts; atbalsta `icode_encode()`, `icode_decode(bytes, limit?)` un `check(batch_limit?, max_arg_len?, max_body_len?)` parametru likumības validāciju
- `CallExtra(ExtraKind, Bytes)`: visam masveida pieprasījuma blokam pievienotā papildu slodzes daļa ar laukiem `kind` un `data`
- `ExtraKind`: papildu datu tipu uzskaitījums; pašlaik pieejams `CaptchaAnswer` un metode `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: CAPTCHA atbildes papildu datu tipa baita konstante
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: noklusējuma ierobežojumi attiecīgi uz viena masveida izsaukuma apjomu, viena parametra garumu un visa pieprasījuma ķermeņa lielumu

### Atbildes kadri un stāvokļu automāts

- `Frame(call_id, state, payload)`: viena RPC atbildes kadra struktūra formātā `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: kodēšana `Bytes` formātā vai tieša pievienošana `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dekodē vienu kadru no norādītā nobīdes punkta vai bezkopēšanas slodzes šķēlumu, atgriežot nākamā kadra nobīdi
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dekodē visus atbildes kadrus vai iterē pa kadriem, izsaucot atpakaļsaucamo funkciju (ja tā atgriež `false`, iterācija tiek pārtraukta)
- `State`: kadru stāvokļu uzskaitījums, kas ietver `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; pieejamas metodes `to_byte()`, `from_byte(b)` un `is_terminal()`
- `FrameError`: kadru dekodēšanas kļūdu tips, kas ietver `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` un metodi `message()`
