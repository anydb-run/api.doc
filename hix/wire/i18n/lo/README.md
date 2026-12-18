# hix/wire

`hix` ກຳນົດໂປໂຕຄອນໄບນາຣີຂອງ RPC ແລະ ຫ້ອງປະກອບເພື່ອເອັນໂຄດ/ດີໂຄດເຟຣມແບບ zero-copy.

ກຳນົດຮູບແບບເຊີນສຳລັບຄຳຮ້ອງຂໍແບບກຸ່ມຂອງລູກຄ້າ `CallLi` (ເອັນໂຄດ `icode`) ແລະ ເຟຣມການຕອບກັບແບບສະຕຣີມຂອງຝ່າຍເຊີບເວີ `Frame`; ມີການເອັນໂຄດ/ດີໂຄດຈຳນວນບໍ່ເປັນບວກຄວາມຍາວປ່ຽນແປງ LEB128, ການແປກ໊າລ໌ເອນູມເຣດສະຖານະ ແລະ ການກວດສອບຂອບເຂດການປະມວນຜົນແບບກຸ່ມ.

ເບິ່ງ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) ສຳລັບການຈັດສັນໃນເວລາເຮັດວຽກ.

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

ສ້າງການກວດສອບຄຳຮ້ອງຂໍແບບກຸ່ມ ແລະ ເອັນໂຄດ/ດີໂຄດເຟຣມການຕອບກັບ:

```moonbit
// ສ້າງການເອີ້ນແບບກຸ່ມທີ່ມີຂໍ້ມູນຂະຫຍາຍ ແລະ ກວດສອບຂອບເຂດ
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

// ເອັນໂຄດ ແລະ ທ່ອງຜ່ານເຟຣມການຕອບກັບແບບສະຕຣີມ
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

### ຄຳຮ້ອງຂໍແບບກຸ່ມ ແລະ ການຂະຫຍາຍ

- `CallLi(id_li, func_li, arg_li, extra_li?)`: ບັນຍາຍການເອີ້ນແບບກຸ່ມທີ່ສົ່ງພ້ອມກັບຄຳຮ້ອງຂໍ HTTP ໜຶ່ງຄັ້ງ; ຮອງຮັບການກວດສອບຄວາມຖືກຕ້ອງຂອງພາລາມິເຕີ `icode_encode()`, `icode_decode(bytes, limit?)` ແລະ `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: ໂຫມດຂໍ້ມູນຂະຫຍາຍທີ່ຕິດພ້ອມກັບຄຳຮ້ອງຂໍທັງໝົດໃນກຸ່ມ; ມີຟີລດ `kind` ແລະ `data`
- `ExtraKind`: ເອນູມເຣດປະເພດການຂະຫຍາຍ; ປັດຈຸບັນມີ `CaptchaAnswer` ແລະ ວິທີການປ່ຽນຄ່າ `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: ຄ່າຄົງທີ່ໄບຕ໌ຂອງປະເພດການຂະຫຍາຍຄຳຕອບກັບຄວາມປຽບພິມກວດສອບ
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: ຂອບເຂດສູງສຸດໂດຍປົກກະຕິສຳລັບການເອີ້ນແບບກຸ່ມໜຶ່ງ, ຄວາມຍາວສູງສຸດຂອງພາລາມິເຕີໜຶ່ງ ແລະ ຂອບເຂດສູງສຸດຂອງໂບດີຄຳຮ້ອງຂໍທັງໝົດ

### ເຟຣມການຕອບກັບ ແລະ ເຄື່ອງຈັກສະຖານະ

- `Frame(call_id, state, payload)`: ໂຄງສ້າງເຟຣມການຕອບກັບ RPC ໜຶ່ງເຟຣມ; ຮູບແບບແມ່ນ `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: ເອັນໂຄດເປັນ `Bytes` ຫຼື ຂຽນຕໍ່ໂດຍກົງລົງໃນ `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: ດີໂຄດເຟຣມໜຶ່ງຈາກຈຸດເລີ່ມຕົ້ນທີ່ກຳນົດ ຫຼື ສ້າງຊິບຂໍ້ມູນໂບດີແບບ zero-copy; ສົ່ງຄືນຈຸດເລີ່ມຕົ້ນຂອງເຟຣມຕໍ່ໄປ
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: ດີໂຄດເຟຣມການຕອບກັບທັງໝົດ ຫຼື ທ່ອງຜ່ານແບບເອີ້ນກັບຕາມແຕ່ລະເຟຣມ (ຈະຢຸດກ່ອນໜ້າຖ້າຟັງຊັນເອີ້ນກັບສົ່ງຄືນ `false`)
- `State`: ເອນູມເຣດສະຖານະຂອງເຟຣມ; ລວມມີ `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; ມີວິທີການ `to_byte()`, `from_byte(b)` ແລະ `is_terminal()`
- `FrameError`: ປະເພດຂໍ້ຜິດພາດໃນການດີໂຄດເຟຣມ; ລວມມີ `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` ແລະ `message()`
