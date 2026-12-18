# crypto

ຫໍສາໄຂການຂະຫຍາຍພື້ນຖານການເຂົ້າລະຫັດ ແລະ ໄບຕ໌ສຸ່ມທີ່ພັດທະນາດ້ວຍ MoonBit ລ້ວນໆ, ຮອງຮັບທັງເປົ້າໝາຍ Native ແລະ Wasm-GC, ບໍ່ຈຳເປັນຕ້ອງອາໄສອິນເຕີເຟສ໌ການເຂົ້າລະຫັດທີ່ແຖມມາໃນ runtime.

ຄອບຄຸມ SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 ແລະ ການທຽບທຽບແບບເວລາຄົງທີ່, ສອດຄ່ອງກັບຄວາມຕ້ອງການການຢືນຢັນ PostgreSQL SCRAM-SHA-256 / MD5 ແລະ ການເຂົ້າລະຫັດຄ່າໂຮຊ; ໄບຕ໌ສຸ່ມໃນດ້ານ Native ຈະອ່ານແຫຼ່ງເອນໂທຣປີຂອງລະບົບຜ່ານອິນເຕີເຟສ໌ດ້ານຄລິບໂຕຂອງແພລດຟອມ, ໃນສະພາບແວດລ້ອມໂຮສ Wasm-GC ເຊັ່ນ Cloudflare Workers ສາມາດສັກແຫຼ່ງສຸ່ມຂອງໂຮສຜ່ານ hook ໄດ້.

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

ຄຳນວນຄ່າໂຮຊຂອງຂໍ້ຄວາມ, ສ້າງກີລັກຈາກຂໍ້ມູນພື້ນຖານ ແລະ ກວດສອບດ້ວຍການທຽບທຽບແບບເວລາຄົງທີ່:

```moonbit
// ຄຳນວນຄ່າໂຮຊ SHA-256 ແລະ HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// ດຳເນີນການສ້າງກີລັກ PBKDF2 ຕາມກົດກະທົບ SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// ໃຊ້ການທຽ
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

ໃນສະພາບແວດລ້ອມທີ່ບໍ່ມີອຸປະກອນສຸ່ມຂອງລະບົບປະຕິບັດການ (ເຊັ່ນ Cloudflare Workers), ລົງທະບຽນແຫຼ່ງສຸ່ມຂອງແພງໃນເວລາເລີ່ມ:

```moonbit
// ເອີ້ນໃຊ້ຕົວສ້າງໄບຕ໌ສຸ່ມລະດັບການເຂົ້າລັບທີ່ແພງສະໜອງ
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

### ສະຫຼຸບ ແລະ ອັນກໍຣິທຶມການຢັ້ງຢືນ

- `sha256(data)` / `sha256_hex(data)`: ຄຳນວນ SHA-256 ເປັນໄບຕ໌ດິບ ຫຼື ຂໍ້ຄວາມຮາດເດຊິມາລ
- `sha1(data)` / `sha1_hex(data)`: ຄຳນວນ SHA-1 ເປັນໄບຕ໌ດິບ ຫຼື ຂໍ້ຄວາມຮາດເດຊິມາລ (ເຊັ່ນ ການກວດກາສະຫຼຸບສະຄຣິບ ແລະ ການຄຳນວນຈັບມື)
- `hmac_sha256(key, msg)`: ຄຳນວນລະຫັດຢັ້ງຢືນຂໍ້ຄວາມ HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: ຄຳນວນກະແຈ PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: ຄຳນວນສະຫຼຸບ MD5, ໃຊ້ສຳລັບການຢັ້ງຢືນ MD5 ດັ້ງເດີມຂອງ PostgreSQL
- `constant_time_eq(a, b)`: ປຽບທຽບຊິບໄບຕ໌ຄວາມຍາວຄົງທີ່ໃນເວລາຄົງທີ່

### ການເຂົ້າລະຫັດ ແລະ ຄວາມສຸ່ມທີ່ປອດໄພ

- `hex_encode(data)` / `hex_decode(str)`: ເຂົ້າລະຫັດຮາດເດຊິມາລຕົວນ້ອຍ ແລະ ດີຄອດຮາດເດຊິມາລ ASCII ທີ່ມີຄວາມຍາວເປັນຈຳນວນຄູ່ຢ່າງເຂັ້ມງວດ, ຖ້າຮູບແບບບໍ່ຖືກຕ້ອງ ຈະສົ່ງ `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: ເຂົ້າລະຫັດ ແລະ ດີຄອດ Base64 ແບບມາດຕະຖານ, ຖ້າຮູບແບບຜິດພາດ ຈະສົ່ງ `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: ເຂົ້າລະຫັດ ແລະ ດີຄອດ Base64 ທີ່ປອດໄພສຳລັບ URL ໂດຍບໍ່ມີການເພີ່ມຕົວແຍກ (RFC 4648), ກວດກາບິດໄບຕ໌ທ້າຍ ແລະ ສົ່ງ `CryptoError` ເມື່ອໄດ້ຮັບຂໍ້ມູນທີ່ບໍ່ຖືກຕ້ອງ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: ຮັບໄບຕ໌ສຸ່ມທີ່ປອດໄພ, ລົງທະບຽນຮູກແຫຼ່ງສຸ່ມເປັນສະເພາະ ແລະ ກວດສອບວ່າສະພາບແວດລ້ອມປັດຈຸບັນມີ CSPRNG ທີ່ໃຊ້ງານໄດ້ຫຼືບໍ່

ເບິ່ງຊອດໄຄ ແລະ ການທົດສອບລະດັບໜ່ວຍໄດ້ທີ່ [crypto](https://github.com/anydb-run/api/tree/main/crypto).
