# hix/wire

Definisi protokol kabel biner RPC `hix` serta pustaka codec frame zero-copy.

Mendefinisikan format kabel permintaan batch klien `CallLi` (pengodean `icode`) dan frame respons streaming sisi server `Frame`, dilengkapi codec bilangan bulat variabel panjang LEB128 tanpa tanda, pemetaan enumerasi status, serta validasi batas batch.

Implementasi penjadwalan runtime lihat [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Contoh Penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Buat permintaan batch, validasi, lalu kodekan dan uraikan frame respons:

```moonbit
// Membuat panggilan batch berisi data ekstensi dan memvalidasi batasnya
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

// Mengodekan dan menelusuri frame respons secara streaming
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Keterangan Antarmuka

### Permintaan Batch dan Ekstensi

- `CallLi(id_li, func_li, arg_li, extra_li?)`: deskripsi panggilan batch yang dibawa dalam satu permintaan HTTP, mendukung validasi keabsahan parameter melalui `icode_encode()`, `icode_decode(bytes, limit?)`, dan `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: muatan ekstensi yang dilampirkan pada keseluruhan batch permintaan, dengan field `kind` dan `data`
- `ExtraKind`: enumerasi jenis ekstensi, saat ini menyediakan `CaptchaAnswer` beserta metode konversi `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: konstanta byte untuk jenis ekstensi jawaban captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: batas panggilan per batch, batas panjang per argumen, dan batas ukuran total body permintaan secara default

### Frame Respons dan Mesin Status

- `Frame(call_id, state, payload)`: struktur satu frame respons RPC, dengan format `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: mengodekan menjadi `Bytes` atau langsung menambahkan ke `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: menguraikan satu frame atau memotong muatan secara zero-copy dari offset yang ditentukan, lalu mengembalikan posisi offset frame berikutnya
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: menguraikan semua frame respons atau menelusurinya dengan callback per frame (berhenti lebih awal bila callback mengembalikan `false`)
- `State`: enumerasi status frame, mencakup `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`, serta menyediakan `to_byte()`, `from_byte(b)`, dan `is_terminal()`
- `FrameError`: jenis kesalahan penguraian frame, mencakup `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)`, dan `message()`
