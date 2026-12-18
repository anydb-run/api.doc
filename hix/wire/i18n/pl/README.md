# hix/wire

`hix` — definicja binarnego protokołu sieciowego RPC oraz biblioteka kodowania i dekodowania ramek bez kopiowania danych.

Definiuje format sieciowy wsadowych żądań klienta `CallLi` (kodowanych za pomocą `icode`) oraz ramek strumieniowej odpowiedzi serwera `Frame`. Zawiera wbudowane kodowanie i dekodowanie bezznakowych liczb całkowitych o zmiennej długości LEB128, mapowanie wyliczeń stanów oraz weryfikację granic przetwarzania wsadowego.

Implementację harmonogramu w czasie wykonania zob. [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Przykład użycia

Wprowadź do `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Skonstruowanie i weryfikacja żądania wsadowego oraz kodowanie i dekodowanie ramek odpowiedzi:

```moonbit
// Skonstruuj wywołanie wsadowe z danymi rozszerzającymi i zweryfikuj granice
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

// Zakoduj i przeiteruj strumieniowo po ramkach odpowiedzi
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Opis interfejsu

### Żądania wsadowe i rozszerzenia

- `CallLi(id_li, func_li, arg_li, extra_li?)`: opis wywołania wsadowego przesyłanego w ramach pojedynczego żądania HTTP. Obsługuje weryfikację poprawności parametrów za pomocą `icode_encode()`, `icode_decode(bytes, limit?)` oraz `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: dane rozszerzające dołączone do całego żądania wsadowego; pola to `kind` i `data`
- `ExtraKind`: wyliczenie typów rozszerzeń; obecnie udostępnia `CaptchaAnswer` oraz metodę konwersji `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: stała bajtowa oznaczająca typ rozszerzenia z odpowiedzią na captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: domyślne limity odpowiednio liczby wywołań w jednej partii, długości pojedynczego parametru oraz całkowitej wielkości ciała żądania

### Ramki odpowiedzi i maszyna stanów

- `Frame(call_id, state, payload)`: struktura pojedynczej ramki odpowiedzi RPC, w formacie `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: koduje ramkę do typu `Bytes` lub bezpośrednio dopisuje zawartość do `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dekoduje pojedynczą ramkę z podanego przesunięcia lub tworzy wycinek danych bez kopiowania; zwraca pozycję przesunięcia następnej ramki
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dekoduje wszystkie ramki odpowiedzi lub iteruje po nich, wywołując funkcję zwrotną dla każdej ramki (przerwanie następuje, gdy funkcja zwrotna zwróci `false`)
- `State`: wyliczenie stanów ramek, obejmujące `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; udostępnia metody `to_byte()`, `from_byte(b)` oraz `is_terminal()`
- `FrameError`: typ błędu dekodowania ramki, obejmujący `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` oraz metodę `message()`
