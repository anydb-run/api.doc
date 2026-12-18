# hix/wire

`hix` Definisi protokol talian binari RPC dan pustaka pengekodan/nyahkod bingkai tanpa salinan nula.

Definisikan format talian bagi permintaan berkelompok klien `CallLi` (pengekodan `icode`) dan bingkai respons penstriman pelayan `Frame`, dengan pengekodan/nyahkod integer tanpa tanda panjang berubah LEB128, pemetaan enumerasi status, serta pengesahan sempadan pemprosesan berkelompok terbina dalam.

Realisasi penjadualan masa jalan boleh didapati di [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Contoh penggunaan

Import dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Bina pengesahan permintaan berkelompok dan kodkan/nyahkod bingkai respons:

```moonbit
// Bina panggilan berkelompok yang mengandungi data lanjutan dan sahkan sempadan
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

// Kodkan dan lalui bingkai respons secara penstriman
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Penerangan antara muka

### Permintaan berkelompok dan lanjutan

- `CallLi(id_li, func_li, arg_li, extra_li?)`: deskripsi panggilan berkelompok yang dibawa dalam satu permintaan HTTP, menyokong pengesahan kesahan parameter `icode_encode()`, `icode_decode(bytes, limit?)` dan `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: muatan lanjutan yang dilampirkan pada keseluruhan permintaan berkelompok, dengan medan `kind` dan `data`
- `ExtraKind`: enumerasi jenis lanjutan, kini menyediakan `CaptchaAnswer` serta kaedah penukaran `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: pemalar bait untuk jenis lanjutan jawapan kod pengesahan
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: had lalai bagi setiap panggilan berkelompok, had panjang setiap parameter, dan had keseluruhan badan permintaan

### Bingkai respons dan mesin keadaan

- `Frame(call_id, state, payload)`: struktur bingkai respons RPC tunggal, dalam format `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: kodkan kepada `Bytes` atau terus tambah ke dalam `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: nyahkod satu bingkai dari ofset yang ditentukan atau potong muatan tanpa salinan nula, dan pulangkan ofset bingkai seterusnya
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: nyahkod semua bingkai respons atau lalui setiap bingkai dengan fungsi balik (berhenti awal jika fungsi balik mengembalikan `false`)
- `State`: enumerasi keadaan bingkai, termasuk `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`, serta menyediakan `to_byte()`, `from_byte(b)` dan `is_terminal()`
- `FrameError`: jenis ralat nyahkod bingkai, termasuk `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` dan `message()`
