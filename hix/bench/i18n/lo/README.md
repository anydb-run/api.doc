# hix/bench

ຊຸດທົດສອບມິຄໂຣເບັນຈ໌ມາກ ແລະ ຜົນປະສິດທິພາບການຈັດສັນແບບຕົ້ນທາງ-ປາຍທາງ ສຳລັບຟ ເວີກ RPC `hix`, ກວມເອົາການເອັນໂຄດ-ດີໂຄດໂປຣໂຕຄອລແບບໄຊເລີນ, ການເອັນໂຄດ Cookie ແລະ ການຈັດສັນຄຳຮ້ອງຂໍຂ້າມສາຍໃນຝັ່ງເຊີບເວີ, ພ້ອມທັງປຽບທຽບກັບການຈັດການອ້າງອີງ `hix` ດັ້ງເດີມຂອງ Rust.

ສ່ວນປະກອບຫຼັກເບິ່ງໄດ້ທີ່ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ແລະ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## ວິທີການເຮັດວຽກ

ເຮັດວຽກຊຸດທົດສອບແບບ release ພາຍໃຕ້ Native ຫຼື Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

ເຮັດວຽກຊຸດທົດສອບຄົບຊຸດທັງ Native, Wasm-GC ແລະ ກຸ່ມປຽບທຽບ Rust ແລ້ວສະແດງຜົນສະຫຼຸບ:

```bash
bun ./hix/bench/script/run.js
```

## ຫົວຂໍ້ການປະເມີນ

- `frame_encode_16` / `frame_encode_into_16`: ການເອັນໂຄດໄຟຣມການຕອບກັບແບບກຸ່ມໂດຍສ່ວນຕົວ ແລະ ການເອັນໂຄດໂດຍນຳໃຊ້ບັບເຟີຮ່ວມ
- `frame_decode_16` / `frame_decode_view_16`: ການດີໂຄດໄຟຣມການຕອບກັບແບບກຸ່ມທັງໝົດ ແລະ ການທ່
- `call_li_roundtrip_8`：ການຮ້ອງຂໍແບບກຸ່ມດ້ວຍ `CallLi` ເພື່ອເຂົ້າລະຫັດ-ອອກລະຫັດ `icode` ແລະ ກວດສອບພາລາມິເຕີແບບໄປ-ກັບ
- `b64url_roundtrip_64`：ປະສິດທິພາບການເຂົ້າລະຫັດ-ອອກລະຫັດ base64url ຂອງ Cookie ເຄື່ອງມື
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：ການຈັດສັນແບບຕົ້ນທາງ-ປາຍທາງສຳລັບການເອີ້ນແບບດຽວ, ການເອີ້ນແບບກຸ່ມພ້ອມກັນ ແລະ ການສົ່ງຂໍ້ມູນແບບສະຕຣີມຈາກຝັ່ງເຊີບເວີ
- `cookie_i_existing`：ເວລາໃນຂະບວນການ RPC ເຕັມຮູບແບບ ເມື່ອຕິດຕັ້ງມິດເດວເວີ `CookieI` ແລະ ສົ່ງ Cookie ເຄື່ອງມືທີ່ຖືກຕ້ອງໄປນຳ
