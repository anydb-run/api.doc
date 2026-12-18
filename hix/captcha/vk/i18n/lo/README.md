# hix/captcha/vk

ໜ່ວຍເກັບຂໍ້ມູນເມລັດກວດສອບຄລິກແບບບໍ່ຮັກສາສະຖານະ ທີ່ອີງໃສ່ Redis / Valkey.

ປະຕິບັດທິດສະຫຼະ `Store` ຂອງ [captcha](https://github.com/anydb-run/api/tree/main/captcha), ຂຽນເມລັດ hex ທີ່ໄດ້ອອກໃຫ້ແລ້ວ ໄປຍັງ Valkey ຫຼື Redis ດ້ວຍກຸງຈີທີ່ມີ TTL, ແລະ ຕັ້ງຄວາມສັບລຶບແບບອະຕອມທິກໃນເວລາກວດສອບເພື່ອປ້ອງກັນການຫຼິ້ນຊ້ຳ, ເໝາະສົມສຳລັບບໍລິການຫຼາຍອິນສະແຕນສ໌ ແລະ ການຕິດຕັ້ງແບບບໍ່ຮັກສາສະຖານະດ້ວຍ Cloudflare Workers.

ເບິ່ງ middleware ຂອງກວດສອບ ແລະ ການຫໍ່ຫຸ້ມໂປຣໂຕຄໍລສະເບີສ ທີ່ [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), ເບິ່ງໄຄລັງ Valkey ທີ່ [vk](https://github.com/anydb-run/api/tree/main/vk).

## ຕົວຢ່າງການໃຊ້ງານ

ເຊື່ອມຕໍ່ໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

ໃຊ້ໄຄລັງໃດໆທີ່ປະຕິບັດ `@vk_client.Executor` ເພື່ອສ້າງໜ່ວຍເກັບຂໍ້ມູນ ແລະ ເຊື່ອມຕໍ່ກັບບໍລິການກວດສອບ:

```moonbit
// ສ້າງໜ່ວຍເກັບຂໍ້ມູນດ້ວຍໄຄລັງ Valkey ຫຼື ໄຄລັງ Peer (ຄຳນຳໜ້າກຸງຈີດ້ວຍເມືອງແມ່ນ "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## ອະທິບາຍເອີ້ນພິມ

- `VkCaptchaStore(exec, prefix?)`: ສ້າງໜ່ວຍເກັບຂໍ້ມູນກວດສອບທີ່ອີງໃສ່ `@vk_client.Executor`, ຄຳນຳໜ້າກຸງຈີດ້ວຍເມືອງແມ່ນ `"cap:"`
- `Store::put(seed, ttl_s~)`: ຕັ້ງຄວາມສັບ `SET <prefix><hex_seed> 1 EX <ttl_s>` ເພື່ອຂຽນເມລັດທີ່ລໍຖ້າກວດສອບ
- `Store::del(seed)`: ຕັ້ງຄວາມສັບ `DEL <prefix><hex_seed>` ເພື່ອໃຊ້ເມລັດ ແລະ ຄືນຄ່າວ່າມີຢູ່ຫຼືບໍ່; ຂໍ້ຜິດພາດທາງການສົ່ງຂໍ້ມູນ ຫຼື ຂໍ້ຜິດພາດໂປຣໂຕຄໍລຖາງລຸ່ມ ຈະຖືກປ່ຽນເປັນ `StoreError` ຄົບຖ້ວນ
