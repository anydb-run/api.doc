# hix/wire

`hix` Definice binárního linkového protokolu RPC a knihovna pro kódování a dekódování rámů s nulovou kopií.

Definuje linkový formát pro hromadné požadavky klienta `CallLi` (kódované pomocí `icode`) a rám streamované odpovědi serveru `Frame`. Součástí je vestavěné kódování a dekódování bez znaménka proměnně dlouhých celých čísel LEB128, mapování výčtů stavů a ověření hranic dávek.

Implementaci časování v době spuštění najdete v [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Vytvoření ověření hromadného požadavku a de/kódování rámů odpovědi:

```moonbit
// Vytvoření hromadného výzovu s rozšířenými daty a ověření hranic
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

// Kódování a průběžné procházení rámů odpovědí
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Popis rozhraní

### Hromadné požadavky a rozšíření

- `CallLi(id_li, func_li, arg_li, extra_li?)`: popis hromadného výzovu přenášeného v jediném požadavku HTTP. Podporuje ověření platnosti parametrů pomocí `icode_encode()`, `icode_decode(bytes, limit?)` a `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: rozšířená užitečná data připojená k celé dávce požadavků. Pole `kind` a `data`.
- `ExtraKind`: výčet typů rozšíření. Aktuálně nabízí `CaptchaAnswer` a metodu pro převod `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: konstanta typu byte pro typ rozšíření s odpovědí na captcha.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: výchozí horní mez počtu výzovů v jedné dávce, horní mez délky jednoho parametru a horní mez celkového těla požadavku.

### Rámy odpovědí a stavy

- `Frame(call_id, state, payload)`: struktura jednoho rámce odpovědi RPC ve formátu `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: zakóduje rámec do `Bytes` nebo ho přímo doplní do `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dekoduje jeden rámec od zadaného posunu nebo vytvoří řez užitečných dat bez kopírování; vrátí pozici dalšího rámce.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dekoduje všechny rámy odpovědí nebo je prochází zpětným voláním pro každý rámec (ukončí se předčasně, pokud zpětné volání vrátí `false`).
- `State`: výčet stavů rámce. Zahrnuje `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` a `MiddlewareErr`. Poskytuje `to_byte()`, `from_byte(b)` a `is_terminal()`.
- `FrameError`: typ chyby při dekódování rámce. Zahrnuje `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` a `message()`.
