# demo/app/gen

ແປກກາງສຳລັບການຈັດສັນເສັ້ນທາງ RPC ແລະ ການເຂົ້າລະຫັດ/ຖອດລະຫັດພາລາມິເຕີ ທີ່ [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ສ້າງຂຶ້ນໂດຍອັດຕະໂນມັດສຳລັບແອັບພລິເຄຊັນຕົວຢ່າງ, ກະລຸນາບໍ່ແກ້ໄຂດ້ວຍມື.

ລວບລວມຟັງຊັນ asynchronous ທີ່ເປີດສາທາລະນະທັງໝົດໃນ [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ແລະ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ສະໜອງຄ່າຄົງທີ່ ID ຟັງຊັນແບບຕົວເລກທີ່ໝັ້ນຄົງ, ແອດັບເຕີຈຸດເຂົ້າຝັ່ງເຊີບເວີ ແລະ ຟັງຊັນການຕິດຕັ້ງດ້ວຍຄລິກດຽວ.

## ສ້າງຄືນໃໝ່

ຫຼັງຈາກແກ້ໄຂການກຳນົດໄອເຕີເຟສ໌ໃນ `demo/app/api` ແລ້ວ, ໃຫ້ດຳເນີນການເຄື່ອງມືສ້າງໂຄດເພື່ອອັບເດດແປກນີ້ ແລະ ການປະກາດຝັ່ງໜ້າ:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ອັກຊອບໄອເຕີເຟສ໌

- `mount(router, cfg?)`：ຕິດຕັ້ງເສັ້ນທາງ `PUT /todo` ແລະ `PUT /probe` ເຂົ້າກັບ `@srv.Router` ແລະ ສົ່ງຄືນໄຣເກີ
- `todo_service(cfg?)` / `probe_service(cfg?)`：ສ້າງອິນສະແຕນซ์ `@core.RpcService` ສຳລັບແຕ່ລະກຸ່ມຕາມລຳດັບ
- `TodoHandler` / `ProbeHandler`：ປະເພດຕົວແຈກຈ່າຍແບບສະຖຽນ ທີ່ປະຕິບັດ `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`：ຄ່າຄົງທີ່ ID ຟັງຊັນ `UInt32` ສຳລັບຂະບວນການໄລຍະໄກແຕ່ລະຕົວ
