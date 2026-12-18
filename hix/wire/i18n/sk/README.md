# hix/wire

`hix` Definícia binárneho protokolu RPC a knižnica na kódovanie a dekódovanie rámikov s nulovým kopírovaním.

Definuje protokólový formát pre hromadné požiadavky klienta `CallLi` (kódované pomocou `icode`) a rámiky prúdovej odozvy servera `Frame`. Zahŕňa zabudované kódovanie a dekódovanie bez znamienkových celočíselných hodnôt v tvare LEB128, mapovanie výčtov stavov a overovanie hraníc dávkovania.

Implementácia plánovania v čase spustenia je uvedená v [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Vytvorenie hromadnej požiadavky s overovaním a kódovaním/dekódovaním rámikov odozvy:

```moonbit
// Vytvorenie hromadného výzovu s rozšírenými údajmi a overenie hraníc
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

// Kódovanie a prúdové prechádzanie rámikov odozvy
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Popis rozhrania

### Hromadné požiadavky a rozšírenia

- `CallLi(id_li, func_li, arg_li, extra_li?)`: popis hromadného výzovu odoslaného v rámci jednej požiadavky HTTP. Podporuje overenie platnosti parametrov pomocou `icode_encode()`, `icode_decode(bytes, limit?)` a `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: rozšírená záťaž pripojená k celej dávke požiadaviek; polia `kind` a `data`.
- `ExtraKind`: výčet typov rozšírení; aktuálne poskytuje `CaptchaAnswer` a metódu konverzie `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: konštanta typu byte pre rozšírenie odpovede na overovací kód.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: predvolené limity – maximálny počet výzov v jednej dávke, maximálna dĺžka jedného parametra a maximálna veľkosť tela požiadavky.

### Rámiky odozvy a stavový automat

- `Frame(call_id, state, payload)`: štruktúra jednotlivého rámika odozvy RPC, formát `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: zakódovanie do `Bytes` alebo priame dopisanie do `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dekódovanie jedného rámika alebo nulokopírovacího rezača záťaže od daného posunu; vráti posun začiatku nasledujúceho rámika.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dekódovanie všetkých rámikov odozvy alebo ich prechádzanie so spätnou väzbou pre každý rámik (ak spätná väzba vráti `false`, iterácia sa predčasne ukončí).
- `State`: výčet stavov rámika, obsahuje `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; poskytuje `to_byte()`, `from_byte(b)` a `is_terminal()`.
- `FrameError`: typ chyby pri dekódovaní rámika, obsahuje `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` a `message()`.
