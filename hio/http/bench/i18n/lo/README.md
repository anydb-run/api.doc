# http/bench

ຊຸດເຄື່ອງມືວັດແທກປະສິດທິພາບຂັ້ນຕ່ຳສຳລັບອົງປະກອບພື້ນຖານຂອງໂປຣໂຕຄອນ HTTP, ແກນສາຍມິດເວີ ແລະ ບໍລິການ HTTP/1.1 ແບບ pipeline, ເພື່ອວັດແທກເວລາທີ່ໃຊ້ໃນການວິເຄາະຫົວຂໍ້ຄຳຮ້ອງຂໍ, ການຈັດສົ່ງເສັ້ນທາງ ແລະ ການຈັດການການເຊື່ອມຕໍ່ແກນສາຍໜ່ວຍຄວາມຈຳ.

ລວມມີ [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ແລະ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1), ສຳລັບການປຽບທຽບ TCP loopback ໃນສະພາບແວດລ້ອມຈິງ ໃຫ້ເບິ່ງທີ່ [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## ວິທີການດຳເນີນງານ

ດຳເນີນການວັດແທກປະສິດທິພາບຂັ້ນຕ່ຳຂອງ HTTP ໃນລະດັບໜ່ວຍຄວາມຈຳພາຍໃຕ້ Native ຫຼື Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

ດຳເນີນການວັດແທກປະສິດທິພາບຂັ້ນຕ່ຳທັງ Native, Wasm-GC ແລະ ການທົດສອບປຽບທຽບ TCP loopback ດ້ວຍຄຳສັ່ງດຽວ:

```bash
bun ./http/bench/script/run.js
```

## ຫົວຂໍ້ການປະເມີນ

- `headers_get_set_64`: ການດຳເນີນການສຳຫຼວດ, ຕັ້ງຄ່າ ແລະ ລຶບ `Headers` ໂດຍບໍ່ສຳຄັນຕົວອັກສອນໃຫຍ່ນ້ອຍ
- `cookie_get_multi_64`: `@base.cookie_get` ດຶງຟີລດທີ່ກຳນົດຈາກຫົວຂໍ້ຄຳຮ້ອງຂໍ `Cookie` ທີ່ມີຫຼາຍຄູ່ຄีย์-ຄ່າ
- `router_mw_put_16`: ການຈັດສົ່ງເສັ້ນທາງ `PUT` ຜ່ານ `Router` ເທິງແກນສາຍມິດເວີເວີ `Cors`, `RealIp` ແລະ `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: ການຈັດການຄຳຮ້ອງຂໍ HTTP/1.1 ແບບ pipeline ທັງ `GET` ແລະ `PUT` ເທິງແກນສາຍໜ່ວຍຄວາມຈຳໂດຍ `@h1.serve_conn`
