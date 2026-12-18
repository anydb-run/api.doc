# demo/app

ຊຸດຕິດຕັ້ງເສັ້ນທາງຫຼັກຂອງແອັບພລິເຄຊັນຕົວຢ່າງແບບຄົບວົງຈອນທີ່ເຮັດວຽກໄດ້ຫຼາຍເປົ້າໝາຍ, ຮອງຮັບການດຳເນີນງານທັງ Native ແລະ Cloudflare Workers.

ລວມເອົາບໍລິການ RPC `/todo` ແລະ `/probe` ທີ່ສ້າງຈາກໂຕເຊື່ອມສ້າງໂຄດ, ຈຸດເຂົ້າສູ່ລະບົບກວດສຸຂະພາບ `/health`, ການກວດສອບຄລິກ, Cookie ຂອງອຸປະກອນ, ການຈຳກັດຂະໜາດຮ່າງຂໍ້ຄວາມ, CORS, ການແກ້ໄຂ IP ຈິງ ແລະ ແຜນນຳ middleware ຂອງບັນທຶກເສັ້ນທາງ.

ເບິ່ງນິຍາມອິນເຕີເຟດຕົວຢ່າງໄດ້ທີ່ [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ແລະ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ສ່ວນໂຄດທີ່ສ້າງອອກໄດ້ຢູ່ [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ສ້າງບໍລິການເສັ້ນທາງ ແລະ ເຊື່ອມຕໍ່ໄປຍັງເຊີບເວີ HTTP ຫຼັກ:

```moonbit
// ສ້າງອິນສະແຕນຊ໌ບໍລິການໂດຍໃຊ້ບ່ອນເກັບການກວດສອບຄລິກໃນໜ່ວຍຄວາມຈຳໂດຍປົກກະຕິ
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ຫຼື ສົ່ງບ່ອນເກັບການກວດສອບຄລິກທີ່ກຳນົດເອງເຂົ້າໄປຢ່າງຊັດເຈນ (ຕົວຢ່າງ: @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

ເຮັດການທົດສອບແບບລວມທັງໝົດເພື່ອກວດສອບການກວດສຸຂະພາບ, ການກວດສອບຄລິກ, RPC ແບບກຸ່ມ, ການສົ່ງຂໍ້ມູນແບບສະໄຕຣມ ແລະ ອິນເຕີເຟດກວດສອບ:

```bash
moon test demo/app
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

- `DEFAULT_BODY_LIMIT`：ຂີດຈຳກັດສູງສຸດຂອງຮ່າງຂໍ້ຄວາມໂດຍປົກກະຕິ, ກຳນົດຄົງທີ່ໄວ້ທີ່ 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`：ສ້າງ `@srv.Service` ຄົບຊຸດໂດຍໃຊ້ບ່ອນເກັບການກວດສອບຄລິກໃນໜ່ວຍຄວາມຈຳ, ຖ້າບໍ່ໄດ້ສົ່ງຄ່າ salt ທີ່ມີຄວາມຍາວຖືກຕ້ອງກໍຈະສ້າງຄ່າສຸ່ມຂຶ້ນເອງ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`：ສ້າງບໍລິການເສັ້ນທາງໂດຍໃຊ້ບ່ອນເກັບຂໍ້ມູນໃດໆທີ່ຈັດການຕາມ `@captcha.Store`, ແລ້ວເຊື່ອມຕໍ່ການກວດສຸຂະພາບ, ເສັ້ນທາງ RPC ທີ່ສ້າງຂຶ້ນ ແລະ `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` ຕາມລຳດັບ
- `reset_demo_state()`：ລີເຊັດສະຖານະບ່ອນເກັບລາຍການທີ່ຕ້ອງເຮັດໃນໜ່ວຍຄວາມຈຳຂອງຕົວຢ່າງ (ໃຊ້ສຳລັບການແຍກການທົດສອບ)
