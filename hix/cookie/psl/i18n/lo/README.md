# hix/cookie/psl

ການແກ້ໄຂຊື່ໄດເມນທີ່ສາມາດລົງທະບຽນໄດ້ໂດຍອີງໃສ່ລາຍການສ່ວນທ້າຍສາທາລະນະ ແລະ ການຂະຫຍາຍນະໂຍບາຍໄດເມນຂອງ Cookie.

ແກ້ໄຂສ່ວນທ້າຍສາທາລະນະຫຼາຍລະດັບອອກໂດຍອີງໃສ່ຄັງກົດທີ່ຕິດຕັ້ງມາໃນໂຕ ແລະ ກວດສອບພອດກັບອັກສອນທີ່ບໍ່ຖືກຕ້ອງ ເພື່ອສະໜອງນະໂຍບາຍ `CookieDomain` ທີ່ແບ່ງປັນ Cookie ອັດຕະໂນມັດຂ້າມໄດເມນຍ່ອຍໃຫ້ແກ່ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

ດຶງດູດໄດເມນທີ່ສາມາດລົງທະບຽນໄດ້ຈາກຄຳຮ້ອງຂໍໂດຍອັດຕະໂນມັດ ແລະ ແບ່ງປັນ Cookie ຂອງອຸປະກອນ:

```moonbit
// ກຳນົດ Cookie Domain ຂອງ api.example.com.cn ເປັນ example.com.cn ໂດຍອັດຕະໂນມັດ
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// ສຳຫຼວດ ແລະ ກວດສອບໄດເມນທີ່ສາມາດລົງທະບຽນໄດ້ແຍກຕ່າງຫາກ
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

- `auto_tld()`: ສົ່ງຄືນນະໂຍບາຍ `@cookie.CookieDomain` ທີ່ຄຳນວນ eTLD+1 ຂອງໄດເມນທີ່ສາມາດລົງທະບຽນໄດ້ແບບໄດນາມິກຕາມໄດເມນໃນຄຳຮ້ອງຂໍ ເມື່ອພົບໄດເມນທີ່ມີພຽງແຕ່ໜຶ່ງທາງ, IP ຫຼື ສ່ວນທ້າຍສາທາລະນະລ້ວນໆ ຈະກັບຄືນໄປໃຊ້ Host-Only
- `fixed(domain)`: ກວດສອບວ່າຄ່າທີ່ປ້ອນເຂົ້າເປັນໄດເມນທີ່ສາມາດລົງທະບຽນໄດ້ທີ່ຖືກຕ້ອງ ແລະ ບໍ່ແມ່ນສ່ວນທ້າຍສາທາລະນະຫຼືບໍ່ ຫາກຜ່ານຈະສ້າງ `@cookie.CookieDomain` ແບບຄົງທີ່ ຖ້າບໍ່ດັ່ງນັ້ນຈະສົ່ງຄ່າ `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: ສຳຫຼວດ eTLD+1 ທີ່ສອດຄ່ອງກັບຊື່ເຮັດໂຮສທີ່ໄດ້ຮັບການປັບໃຫ້ເປັນມາດຕະຖານ (ຕັດພອດ, ຈຸດທ້າຍສຸດ ແລະ ປ່ຽນເປັນໂຕພິມນ້ອຍອອກ) ຖ້າຄ່າທີ່ປ້ອນເຂົ້າເປັນ IP, localhost, ສ່ວນທ້າຍສາທາລະນະລ້ວນໆ ຫຼື ມີໂຄງສ້າງບໍ່ຖືກຕ້ອງ ຈະສົ່ງຄ່າ `None`
