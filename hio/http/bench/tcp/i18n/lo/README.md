# http/bench/tcp

ການທົດສອບປຽບທຽບປະສິດທິພາບການສົ່ງຂໍ້ມູນຂອງເຊີບເວີ TCP ແບບ loopback ສຳລັບ HTTP/1.1 ໂດຍປຽບທຽບເຊີບເວີທີ່ພັດທະນາເອງ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ກັບ `moonbitlang/core/async/http` ຂອງທາງການ ໃນເງື່ອນໄຂການກົດດັນແບບ concurrent ທີ່ເຄື່ອງດຽວກັນ.

ການທົດສອບປຽບທຽບລະດັບໜ່ວຍຄວາມຈຳ (memory-level micro-benchmark) ໃຫ້ເບິ່ງທີ່ [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## ວິທີການດຳເນີນການ

ການທົດສອບປຽບທຽບນີ້ສະໜັບສະໜູນແຕ່ Native target ເທົ່ານັ້ນ, ສາມາດດຳເນີນການໂດຍກົງ ຫຼື ໃຊ້ສະຄຣິບສະຫຼຸບເພື່ອສະແດງຜົນປຽບທຽບປະສິດທິພາບການສົ່ງຂໍ້ມູນ:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## ລາຍການການທົດສອບ

- `tcp_get_c1_300`: ການສົ່ງຄຳຮ້ອງຂໍ `GET /health` ຢ່າງຕໍ່ເນື່ອງຜ່ານ persistent connection ເສັ້ນດຽວ
- `tcp_get_c16_1600`: ການສົ່ງຄຳຮ້ອງຂໍ `GET /health` ຜ່ານ persistent connections ຫຼາຍເສັ້ນແບບ concurrent
- `tcp_put128_c16_1600`: ການສົ່ງຄຳຮ້ອງຂໍ echo `PUT /echo` ໂດຍສົ່ງ payload ຂະໜາດ 128 ໄບຕ໌ຜ່ານ persistent connections ຫຼາຍເສັ້ນແບບ concurrent
