# hix/cookie

ມິດເດວແວຣສຳລັບການອອກ Cookie ແບບບໍ່ຮັກສາສະຖານະ (ຊື່ໂດຍປົກກະຕິແມ່ນ `i`), ການຕໍ່ອາຍຸອັດຕະໂນມັດ ແລະ ການດຶງຂໍ້ມູນຕົວຕົນຜູ້ໃຊ້ແບບອະສິນຄະນະ.

ລະຫັດລະບຸອຸປະກອນແຕ່ລະໜ່ວຍປະກອບດ້ວຍຕົວສຸ່ມທາງການເຂົ້າລັບ 16 ໄບ ແລະ ລະຫັດໄລຍະເວລາອອກ Cookie 3 ໄບ, ເຊິ່ງຈະຖືກເຂົ້າລະຫັດເປັນສາຍ base64url 26 ອັກສອນ. ເມື່ອເຂົ້າໃຊ້ເທື່ອທຳອິດຈະອອກ Cookie ທີ່ມີແຕັກ `HttpOnly` ແລະ ອາຍຸຍາວໂດຍອັດຕະໂນມັດ; ເມື່ອຮອດໄລຍະຕໍ່ອາຍຸກໍຈະສ້າງ Cookie ໃໝ່ໂດຍອັດຕະໂນມັດ, ພ້ອມທັງຮອງຮັບການໂຫຼດຮັດໄອສ໌ຂອງຊັອບຜູ້ໃຊ້ຕາມຄວາມຕ້ອງການ.

ຖ້າຕ້ອງການດຶງ eTLD+1 ຂອງໂດເມນທີ່ສາມາດລົງທະບຽນໄດ້ໂດຍອັດຕະໂນມັດຈາກລາຍການສ່ວນຕໍ່ທ້າຍສາທາລະນະ ເພື່ອແບ່ງປັນ Cookie ຂ້າມຊັ້ນຍ່ອຍ, ກະລຸນາໃຊ້ຄູ່ກັບ [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ກຳນົດຄ່າມິດເດວແວຣ ແລະ ດຶງຂໍ້ມູນຕົວຕົນຂອງອຸປະກອນ ແລະ ຜູ້ໃຊ້ໃນຟັງຊັນຈັດການ RPC:

```moonbit
// ສ້າງມິດເດວແວຣທີ່ມີຟັງຊັນກັບຄືນສຳລັບການສອບຖາມຕົວຕົນຜູ້ໃຊ້
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // ການຄືນຄ່າ 0UL ສະແດງວ່າເປັນຜູ້ເຂົ້າຊົມ, ສ່ວນຄ່າທີ່ບໍ່ແມ່ນສູນແມ່ນ Uid ຂອງຜູ້ໃຊ້ທີ່ລອກອິນແລ້ວ
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// ດຶງໃຊ້ຕາມຄວາມຕ້ອງການໃນຟັງຊັນຈັດການ RPC (ຜົນລັບຈະຖືກເຊື່ອງໄວ້ໃນຊຸດດຽວກັນໂດຍອັດຕະໂນມັດ)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

### ມິດເດວແວຣ ແລະ ນະໂຍບາຍໂດເມນ

- `CookieI()`: ສ້າງມິດເດວແວຣ Cookie ສຳລັບອຸປະກອນໂດຍປົກກະຕິ (ຊື່ `"i"`, ໃຊ້ໄດ້ແຕ່ກັບໂດເມນປັດຈຸບັນ, ຕໍ່ອາຍຸໂດຍປົກກະຕິທຸກໆ 12 ມື້)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: ສ້າງ ແລະ ເຊື່ອມຕໍ່ຟັງຊັນກັບຄືນສຳລັບແກ້ໄຂຕົວຕົນຜູ້ໃຊ້ແບບອະສິນຄະນະ; ຟັງຊັນຫຼັງຍັງຮັບ `@srv.Request` ເພີ່ມເຕີມ
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: ກຳນົດຊື່ Cookie, ນະໂຍບາຍໂດເມນ, ແຕັກ `Secure` ແລະ ການຕັດສິນວ່າຈະໄວ້ໃຈ `X-Forwarded-Host` ຫຼືບໍ່
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: ກຳນົດໄລຍະເວລາຕໍ່ອາຍຸ ແລະ ແຫຼ່ງຂໍ້ມູນເວລາ
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: ກຳນົດ ຫຼື ປ່ຽນຜູ້ແກ້ໄຂຕົວຕົນຜູ້ໃຊ້ແບບອະສິນຄະນະສຳລັບອິນສະແຕນທີ່ມີຢູ່ແລ້ວ
- `CookieI::wrap(next)`: ປະຕິບັດ `@srv.Layer` ໂດຍສົ່ງຕໍ່ລະຫັດລະບຸອຸປະກອນ ແລະ ຟັງຊັນກັບຄືນສຳລັບການສອບຖາມໄປຍັງແອັດຣິບູດຂອງຄຳຮ້ອງຂໍ, ພ້ອມທັງຂຽນ `Set-Cookie` ຕາມຄວາມຕ້ອງການ
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: ກຳນົດນະໂຍບາຍ `Domain` ແບບ Host-Only, ໂດເມນຄົງທີ່ ຫຼື ການແກ້ໄຂແບບກຳນົດເອງ

### ການດຶງຕົວຕົນ ແລະ ປະເພດຂໍ້ມູນ

- `extract_device(ctx)`: ດຶງ `DeviceId` ຂອງຊຸດປັດຈຸບັນ; ຖ້າບໍ່ໄດ້ເຊື່ອມຕໍ່ມິດເດວແວຣໄວ້ ຈະສ້າງລະຫັດລະບຸໃໝ່ຊົ່ວຄາວ
- `extract_guest_uid(ctx)`: ເອີ້ນຟັງຊັນກັບຄືນສຳລັບການສອບຖາມທີ່ກຳນົດໄວ້ເພື່ອດຶງ `GuestUid` (ຄ່າ `0` ສຳລັບຜູ້ທີ່ບໍ່ໄດ້ລອກອິນ) ແລະ ໃຊ້ຄ່າເຊື່ອງຮ່ວມກັບ `extract_uid` ໃນຊຸດດຽວກັນ
- `extract_uid(ctx)`: ດຶງ `Uid` ຂອງຜູ້ໃຊ້ທີ່ລອກອິນແລ້ວ; ຖ້າການສອບຖາມຄືນຄ່າ `0` ຈະສົ່ງຂໍ້ຜິດພາດສະຖານະ `NeedSignin`
- `DeviceId`: ມີ `to_bytes()`, `to_base64()` (ກີລູກສາຍ 22 ອັກສອນ), `is_new()` ແລະ `is_renewed()`
- `Uid` / `GuestUid`: ປະເພດຫໍ່ຫຸ້ມສຳລັບຕົວຕົນຜູ້ໃຊ້, ສາມາດເອົາລະຫັດລະບຸ `UInt64` ອອກມາໂດຍໃຊ້ `val()`
- `CookieError`: ຂໍ້ຜິດພາດຈາກການກວດສອບການກຳນົດຄ່າ, ປະກອບມີ `BadDomain`, `BadName` ແລະ `message()`

### ການເຂົ້າລະຫັດ ແລະ ຟັງຊັນຊ່ວຍກ່ຽວກັບຄ່າຄົງທີ່

- `b64url_encode(data)` / `b64url_decode(str)`: ເຂົ້າ ແລະ ແກ້ໄຂ base64url ໂດຍບໍ່ມີການເພີ່ມ padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: ຟັງຊັນຊ່ວຍສຳລັບການປັບໂດເມນໃຫ້ເປັນມາດຕະຖານ ແລະ ກວດສອບໂຄງສ້າງ
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: ຄ່າຄົງທີ່ສຳລັບຊື່ Cookie ໂດຍປົກກະຕິ, ໄລຍະເວລາຕໍ່ອາຍຸໂດຍປົກກະຕິ, ຈຳນວນໄບຂອງລະຫັດລະບຸອຸປະກອນ ແລະ ຄ່າສູງສຸດຂອງໄລຍະເວລາມີຜົນ
