# hix/wire

`hix` RPC binary wire protocol definition and zero-copy frame encoding/decoding library.

Defines the wire format for client-side batch requests `CallLi` (encoded via `icode`) and server-side streaming response frames `Frame`, with built-in unsigned variable-length integer (LEB128) codec, state enum mapping, and batch boundary validation.

See [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) for the runtime scheduling implementation.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Construct and validate batch requests, then encode/decode response frames:

```moonbit
// Construct a batch call with extension data and validate boundaries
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

// Encode and stream-iterate response frames
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Interface Documentation

### Batch Requests and Extensions

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Describes the batch calls carried in a single HTTP request; supports `icode_encode()`, `icode_decode(bytes, limit?)`, and parameter validity checks via `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: Extension payload attached to the entire batch of requests, with fields `kind` and `data`
- `ExtraKind`: Extension type enum; currently provides `CaptchaAnswer` and a `to_byte()` conversion method
- `EXTRA_CAPTCHA_ANSWER`: Byte constant for the CAPTCHA answer extension type
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Default limits for per-batch call count, per-argument length, and total request body size

### Response Frames and State Machine

- `Frame(call_id, state, payload)`: Structure of a single RPC response frame, wire format: `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Encodes to a `Bytes` value or appends directly into an `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Decodes a single frame from a given offset, or returns a zero-copy slice of the payload; returns the offset of the next frame
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Decodes all response frames, or iterates frame-by-frame via callback (iteration stops early when the callback returns `false`)
- `State`: Frame state enum, including `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, and `MiddlewareErr`; provides `to_byte()`, `from_byte(b)`, and `is_terminal()`
- `FrameError`: Frame decoding error type, with variants `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)`, and a `message()` method
