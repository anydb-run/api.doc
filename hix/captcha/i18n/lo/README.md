# hix/captcha

ເມດເວີ CAPTCHA ແບບຄລິກເລືອກ ແລະ ການຫໍ່ຫຸ້ມໂປຣໂຕຄອລສາຍ ສຳລັບຊີ້ວີເອນເດີ RPC `hix`

ເມື່ອຕິດຕັ້ງເມດເວີເຣົາຕ໌ HTTP ແລ້ວ ຈະຈັດການການສົ່ງໂຈ໊ຍ CAPTCHA ໄປຍັງ `POST /captcha` ໂດຍອັດຕະໂນມັດ ແລະ ເມື່ອຟັງຊັນປະມວນຜົນ RPC ເອີ້ນ `extract_captcha` ຈະດີໂຄດພິກັດການຄລິກຂອງຜູ້ໃຊ້ຈາກພາຍະຂໍ້ມູນຂະຫຍາຍຂອງຄຳຮ້ອງຂໍແບບກຸ່ມ ເອີ້ນການກວດສອບຂັ້ນຕ່ຳ ແລະ ຖ້າລົ້ມເຫຼືອ ຫຼື ຂໍ້ມູນຫາຍໄປ ຈະສົ່ງໂຈ໊ຍໃໝ່ພ້ອມກັບເຟຣມສະຖານະ `Captcha` ໂດຍອັດຕະໂນມັດ

ເອັນຈິນ CAPTCHA ແບບອະນຸພາກຂັ້ນຕ່ຳ ເບິ່ງໄດ້ທີ່ [captcha](https://github.com/anydb-run/api/tree/main/captcha) ສ່ວນການເກັບຮັກສາຊີດແບບບໍ່ມີສະຖານະໂດຍອາໄສ Valkey/Redis ເບິ່ງໄດ້ທີ່ [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)

## ຕົວຢ່າງການໃຊ້

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ຕິດຕັ້ງເມດເວີ CAPTCHA ແລະ ດຶງເອົາຜົນກວດສອບໃນຈຸດເຂົ້າ RPC ທີ່ຖືກປ້ອງກັນ:

```moonbit
// ສ້າງອິນສະແຕນຊ໌ CAPTCHA ຂັ້ນຕ່ຳ ແລະ ຕິດຕັ້ງເມດເວີ (ໂດຍປົກກະຕິຟັງຢູ່ POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// ເອີ້ນຕົວດຶງເອົາພາຍໃນອິນເຕີເຟດ RPC ທີ່ຕ້ອງການການກວດສອບວ່າເປັນມະນຸດ
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

### ເມດເວີ ແລະ ຕົວດຶງເອົາ

- `DEFAULT_CAPTCHA_PATH`: ເສັ້ນທາງເຣົາຕ໌ສ້າງຄວາມທ້າທາຍໂດຍປົກກະຕິ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ຂະໜາດໄບຕ໌ສູງສຸດທີ່ອະນຸຍາດສຳລັບພາຍະຂໍ້ມູນຂະຫຍາຍຂອງຄຳຕອບການຄລິກ
- `CaptchaLayer(cap, path?)`: ປະຕິບັດຕາມ `@srv.Layer` ດັກ `POST <path>` ສົ່ງຄືນຄວາມທ້າທາຍທີ່ເຂົ້າລະຫັດ `icode` ແລະ ຕັ້ງຄ່າ `Cache-Control: no-store` ພ້ອມທັງສັກເຂົ້າໜ່ວຍຍອດກວດສອບໃຫ້ RPC ຂັ້ນລຸ່ມ
- `Captcha()`: ປະເພດແທັກທີ່ຊີ້ວ່າ CAPTCHA ຜ່ານການກວດສອບ
- `extract_captcha(ctx)`: ດີໂຄດຄຳຕອບການຄລິກຈາກ `ctx.captcha_answer()` ແລະ ກວດສອບ (ກວດສອບພຽງຄັ້ງດຽວຕໍ່ກຸ່ມ) ຖ້າຂໍ້ມູນຫາຍໄປ ຫຼື ກວດສອບລົ້ມເຫຼືອ ຈະສ້າງຄວາມທ້າທາຍໃໝ່ ແລະ ສົ່ງ `Status(Captcha, ...)` ທີ່ມີພາຍະຂໍ້ມູນເຂົ້າລະຫັດອອກມາ

### ເຄື່ອງມືຊ່ວຍດ້ານໂປຣໂຕຄອລສາຍ ແລະ ການເຂົ້າລະຫັດ

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: ປະເພດຫໍ່ຫຸ້ມສຳລັບຊີດ CAPTCHA ຂະໜາດຄົງທີ່ 16 ໄບຕ໌
- `WireKind` / `WireRound` / `WireChallenge`: ໂຄງສ້າງໂປຣໂຕຄອລສາຍຂອງຄວາມທ້າທາຍທີ່ສອດຄ່ອງກັບ `Captcha.hix` ຂອງຟຣອນເອນ ຮອງຮັບ `icode_encode()` ແລະ `icode_decode(bytes, limit?)`
- `ClickAnswer`: ໂຄງສ້າງຄຳຕອບທີ່ຟຣອນເອນສົ່ງມາ ປະກອບດ້ວຍ `seed` ແລະ ກອງທຶນພິກັດ `clicks`
- `encode_challenge(ch)`: ປ່ຽນ `@captcha.Challenge` ເປັນ `WireChallenge` ແລະ ເຂົ້າລະຫັດເປັນໄບຕ໌
- `decode_click_answer(bytes)`: ດີໂຄດຄຳຕອບຂອງໄຄແລນ ແລະ ສົ່ງຄືນ `(seed, Array[@captcha.Click])`
