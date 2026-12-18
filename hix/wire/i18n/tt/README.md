# hix/wire

`hix` RPC икелек сызык протоколы билгеләмәсе һәм нуль күчерүле кадр кодлау-кодтан чыгару китапханәсе.

Клиентның массакүләм соравы `CallLi`（`icode` белән кодланган）һәм серверның агымлы җавап кадры `Frame` өчен сызык форматын билгели; эчтә тамасыз үзгәрүчән озынлыклы бөтен саннарны LEB128 белән кодлау-кодтан чыгару, халәт перечислениеләрен карталаштыру һәм массакүләм эшкәртү чикләрен тикшерү бар.

Эш вакытындагы планлаштыру гамәлгә ашырылышы [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) бүлегендә күрсәтелгән.

## Куллану мисалы

`moon.pkg` эченә кертегез：

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Массакүләм соравны төзегез, тикшерегез һәм җавап кадрларын кодлагыз/кодтан чыгарыгыз：

```moonbit
// Киңәйтелгән мәгълүматларны үз эченә алган массакүләм чакыруны төзегез һәм чикләрен тикшерегез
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

// Кодлагыз һәм җавап кадрларын агымлы рәвештә үтегез
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Интерфейс аңлатмасы

### Массакүләм соравлар һәм киңәйтелмәләр

- `CallLi(id_li, func_li, arg_li, extra_li?)`：бер HTTP соравы белән җибәрелә торган массакүләм чакыру тасвирламасы; `icode_encode()`, `icode_decode(bytes, limit?)` һәм `check(batch_limit?, max_arg_len?, max_body_len?)` параметрларының законлылыгын тикшерүне хуплый
- `CallExtra(ExtraKind, Bytes)`：бөтен массакүләм соравга өстәлә торган киңәйтелгән йөк; кырлары — `kind` һәм `data`
- `ExtraKind`：киңәйтелмә төрләре перечислениесе; хәзерге вакытта `CaptchaAnswer` һәм `to_byte()` әверелдерү ысулын тәкъдим итә
- `EXTRA_CAPTCHA_ANSWER`：капча җавабы киңәйтелмәсе төренең байт константасы
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`：бер массакүләм чакыруның, бер параметрның озынлыгының һәм сорав тәненең гомуми күләменең стандарт максималь чикләре

### Җавап кадрлары һәм халәтләр автоматы

- `Frame(call_id, state, payload)`：бер RPC җавап кадры структурасы; форматы — `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`：`Bytes` рәвешендә кодлый яки турыдан-туры `@buf.ByteBuf` эченә өсти
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`：билгеләнгән тайпылыштан бер кадрны кодтан чыгара яки нуль күчерүле йөк киҫелешен ала; киләсе кадрның тайпылыш урынын кайтара
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`：барлык җавап кадрларын кодтан чыгара яки кадрлар буенча callback белән үтә（callback `false` кайтарганда, үтү алдан туктатыла）
- `State`：кадр халәтләре перечислениесе; аңа `Ok`、`StreamItem`、`StreamEnd`、`Err`、`Captcha`、`NeedSignin`、`NoPermission`、`RateLimit`、`Timeout`、`MissFunc`、`ArgsInvalid`、`BatchLimit`、`Internal`、`MiddlewareErr` керә; `to_byte()`, `from_byte(b)` һәм `is_terminal()` ысулларын тәкъдим итә
- `FrameError`：кадрны кодтан чыгару хаталары төре; аңа `Truncated`、`Overflow`、`NonMinimalVarint`、`BadState(Byte)` һәм `message()` керә
