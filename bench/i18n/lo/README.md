# bench

ຫ້ອງປະກອບຊ່ວຍທົດສອບເບນຊ໌ປະສິດທິພາບຂະໜາດນ້ອຍທີ່ແບ່ງປັນລະຫວ່າງຊັ້ນຜັງ, ໃຫ້ຕົວຈັບເວລາຄ່າມັດທະຍະທີ່ປັບຕົວໄດ້, ຕົວສ້າງຂໍ້ມູນທົດສອບແບບກຳນົດຄ່າໄດ້ ແລະ ເຄື່ອງມືຈັດຮູບແບບຕົວຊີ້ວັດ JSON, ຮອງຮັບເປົ້າໝາຍ Native, Wasm, Wasm-GC ແລະ JS.

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

ໃຊ້ຕົວຈັບເວລາຄ່າມັດທະຍະທີ່ປັບຕົວໄດ້ເພື່ອວັດແທກເວລາໃນແກນໃນໂໝດສົດໄລ ແລະ ໂໝດອະສົງໄຂ, ແລະ ສົ່ງອອກຕົວຊີ້ວັດໂຄງສ້າງເອກະພາບ:

```moonbit
// ກະກຽມຊິບຂໍ້ມູນອິນພຸດແບບກຳນົດຄ່າໄດ້ ແລະ ດຳເນີນການຈັບເວລາເບນຊ໌ຂະໜາດນ້ອຍແບບປັບຕົວໄດ້
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// ສົ່ງອອກຕົວຊີ້ວັດ JSON ໃນຮູບແບບຜົນຜະລິດຕໍ່ໄບ
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

### ການຈັບເວລາຄ່າມັດທະຍະທີ່ປັບຕົວໄດ້

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: ກຳນົດຄ່າຈຳນວນຄັ້ງການເຮັດຊ້ຳຜ່ານການອຸ່ນເຄື່ອງໜຶ່ງຄັ້ງ ຫຼື ການປັບຄ່າຕາມງົບປະມານເວລາ ແລະ ສົ່ງຄືນ `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: ວັດແທກເວລາຄ່າມັດທະຍະຕໍ່ໜ່ວຍໄມໂຄຣວິນາທີຂອງແຕ່ລະຮອບສຳລັບບາດລູກຮ້ອນແບບອະສົງໄຂ

### ຂໍ້ມູນແບບກຳນົດຄ່າໄດ້ ແລະ ຕົວຊີ້ວັດ JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: ສ້າງລຳດັບໄບແບບສຸ່ມປອມທີ່ສາມາດຜະລິດຄືເກົ່າໄດ້ຂ້າມການທົດສອບເບນຊ໌
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: ສ້າງອັບເຈັກ JSON ຂອງຜົນການທົດສອບເບນຊ໌ມາດຕະຖານ

ເບິ່ງຊອບແວແຫຼ່ງທີ່ມາ ແລະ ການທົດສອບໄດ້ທີ່ [bench](https://atomgit.com/anydb/api/tree/main/bench).
