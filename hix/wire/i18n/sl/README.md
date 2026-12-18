# hix/wire

`hix` Določitev binarnega vrstičnega protokola za RPC in knjižnica za kodiranje/odkodiranje okvirjev brez kopiranja.

Definira obliko vrstice za množične zahtevke odjemalca `CallLi` (kodirani z `icode`) in pretočne odzivne okvire strežnika `Frame`. Vgrajeno podpira kodiranje in odkodiranje neznakovanih celih števil spremenljive dolžine LEB128, preslikavo niza stanj ter preverjanje meja obdelave v paketih.

Izvedba načrtovanja v času izvajanja si oglejte v [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Primer uporabe

Uvozite v `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Ustvarjanje množičnega zahtevka z preverjanjem ter kodiranje in odkodiranje odzivnih okvirjev:

```moonbit
// Ustvarite množični klic z razširitvenimi podatki in preverite meje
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

// Kodirajte in pretočno prehodite po odzivnih okvirih
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Opis vmesnikov

### Množični zahtevki in razširitve

- `CallLi(id_li, func_li, arg_li, extra_li?)`: opis množičnega klica, poslanega v enem zahtevku HTTP. Podpira `icode_encode()`, `icode_decode(bytes, limit?)` ter preverjanje veljavnosti parametrov `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: razširitveno breme, priloženo celotnemu sklopu zahtevkov. Polji sta `kind` in `data`
- `ExtraKind`: niza tipov razširitev. Trenutno vključuje `CaptchaAnswer` in metodo za pretvorbo `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: konstanta bajta za tip razširitve z odgovorom na CAPTCHA
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: privzete omejitve za število klicev v paketu, največjo dolžino posameznega parametra oziroma celotno velikost telesa zahtevka

### Odzivni okviri in stanjski stroj

- `Frame(call_id, state, payload)`: struktura posameznega odzivnega okvirja RPC. Oblika je `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: kodira okvir v `Bytes` oziroma ga neposredno doda v `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: z določenega premika odkodira en okvir oziroma ustvari rez bremena brez kopiranja ter vrne položaj naslednjega okvirja
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: odkodira vse odzivne okvire oziroma jih prehodite s klicno funkcijo za vsak okvir (prekinitev, če klicna funkcija vrne `false`)
- `State`: niza stanj okvirja, ki vključuje `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` in `MiddlewareErr`. Zagotavlja `to_byte()`, `from_byte(b)` in `is_terminal()`
- `FrameError`: tipi napak pri odkodiranju okvirja, ki vključujejo `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` in `message()`
