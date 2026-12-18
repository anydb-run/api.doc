# captcha

ລະປະສ້າງ ແລະ ກວດສອບຄອດສ້າງແບບຄລິກອະນຸພາກແສງສາຍ, ຮອງຮັບເປົ້າໝາຍ Native, Wasm, Wasm-GC ແລະ JS ໄປພ້ອມກັນ.

ພາບຄວາມທ້າຖືກແຮນເດີເປັນອະນິເມຊັນ WebP ແບບໄດນາມິກ, ໂດຍພາຍໃນອາໄສ [webp](https://github.com/anydb-run/api/tree/main/webp) ເພື່ອເຮັດການເຂົ້າລະຫັດອະນິເມຊັນແບບສູນເສຍຂໍ້ມູນ, ແລະ ຜ່ານ [blake3](https://github.com/anydb-run/api/tree/main/blake3) ການສ້າງຄີແບບກຳນົດຄ່າໄດ້ ພ້ອມກັບກະແສ WyRand ແບບປຽບສຸ່ມ ເພື່ອຮັບປະກັນວ່າບໍລິເວນຕົກລົງໄດ້ແບບບໍ່ຮັກສາສະຖານະຈະກົງກັບການຈັດຕັ້ງ Rust ຕາມພິກັດແຕ່ລະຈຸດ.

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

ສ້າງຄອດ, ແຮນເດີຄຳແນະນຳແບບໂຕຕອບ, ບັນທຶກແບບອະຊິງໂນຣນ ແລະ ກວດສອບການຄລິກຂອງຜູ້ໃຊ້:

```moonbit
// ວິທີຟັງຊັນບໍລິສຸດທີ່ບໍ່ມີ I/O (ເໝາະສົມກັບກໍລະນີທີ່ໂຮສເຊີຄວບຄຸມການບັນທຶກແບບອະຊິງໂນຣນເອງ)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// ໂຮສເຊີບັນທຶກແບບອະຊິງໂນຣນລົງໜ່ວຍເກັບຂໍ້ມູນ ແລະ ເມື່ອກວດສອບຈະລຶບ seed ແບບອະຕອມມິກ ກ່ອນກວດສອບພິກັດການຄລິກ
@captcha.verify_clicks(cfg, salt, seed, clicks)

// ວິທີ Store ອະຊິງໂນຣນ (ຮອງຮັບການ suspend coroutine ເພື່ອເຊື່ອມຕໍ່ກັບໜ່ວຍເກັບຂໍ້ມູນດ້ານຫຼັງ)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// ສ້າງຄວາມທ້າ ແລະ ບັນທຶກແບບອະຊິງໂນຣນລົງ store (ມີ ttl_s~ ວິນາທີສຳລັບການໝົດອາຍຸ)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips ແມ່ນຮູບແບບຄຳແນະນຳ SVG ທີ່ຈັດລຽງຕາມລຳດັບ, ch.rounds[0].webp ແມ່ນກະແສໄບຕ໌ WebP ແບບໄດນາມິກ

// ເມື່ອກວດສອບຈະກະຕຸ້ນການ consume seed ແບບອະຕອມມິກດ້ວຍ del(seed), ຫຼັງຈາກກວດສອບແລ້ວຈະຍົກເລີກ seed
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

ໃຊ້ຟັງຊັນເອກະລາດເພື່ອຄຳນວນບໍລິເວນຕົກລົງໄດ້ ຫຼື ສ້າງຄວາມທ້າໜຶ່ງຮອບ:

```moonbit
// ຄຳນວນພຽງຈຸດກວດສອບ, ບໍ່ດຳເນີນການແຮນເດີພາບ
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// ແຮນເດີຮູບແບບໂຕຕອບ ແລະ WebP ແບບໄດນາມິກຂອງຮອບທີ່ກຳນົດແບບເອກະລາດ
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## ຂໍ້ມູນອິນເຕີເຟດ

### ສັນຍາກຳການບັນທຶກແບບອະຊິງໂນຣນ

- `Store`: ລັກສະນະຂອງການບັນທຶກສະຖານະຄວາມທ້າແບບອະຊິງໂນຣນໜຶ່ງຄັ້ງດ້ວຍ coroutine, ປະກອບມີ `async fn put(Self, Bytes, ttl_s~ : Int32)` (ບັນທຶກ seed ແລະ ເວລາໝົດອາຍຸລະດັບວິນາທີ) ແລະ `async fn del(Self, Bytes) -> Bool` (ລຶບແບບອະຕອມມິກ ແລະ ສົ່ງຄືນວ່າ seed ຍັງໃຊ້ການໄດ້ຫຼືບໍ່)
- `MemStore(max_entries?, now_ms?)`: ການຈັດຕັ້ງອ້າງອີງຂອງ `Store` ແບບ memory-mapped, ຮອງຮັບຂີດຈຳກັດຈຳນວນເອນທຣີສູງສຸດ ແລະ ການກຳນົດ clock callback ເອງ

### ຈຸດເຂົ້າສູ່ການສ້າງ ແລະ ກວດສອບ

- `Config` / `Config::default()`: ກຳນົດຄວາມກວ້າງ-ສູງຂອງແຜ່ນແຕ້ມ, ຄຸນນະພາບການເຂົ້າລະຫັດ, ເວລາໝົດອາຍຸ, ຈຳນວນຮອບ ແລະ ຄ່າອະນຸລັກການຕົກລົງໄດ້
- `create_challenge(cfg, salt, seed)`: ຟັງຊັນບໍລິສຸດທີ່ບໍ່ມີ I/O, ສ້າງ `Challenge` ທີ່ປະກອບມີທຸກຮອບ
- `verify_clicks(cfg, salt, seed, clicks)`: ຟັງຊັນບໍລິສຸດທີ່ບໍ່ມີ I/O, ກວດສອບພິກັດການຄລິກ ແລະ ສະຖານະການຕົກລົງໄດ້ຂອງເຂດວົງມົນໂດຍບໍ່ມີການຈັດສັນເພີ່ມເຕີມ
- `Captcha(store, salt, config?)`: ຜູກຕິດ salt ຂອງການຕິດຕັ້ງ, ການກຳນົດ `Config` ແບບເລືອກ ແລະ ໜ່ວຍເກັບຂໍ້ມູນດ້ານຫຼັງ, ພ້ອມທັງກວດສອບພາລາມິເຕີ
- `Captcha::create_with_seed(seed)`: ສ້າງ `Challenge` ແບບອະຊິງໂນຣນ ແລະ ບັນທຶກລົງ `store` ດ້ວຍ `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: ກະຕຸ້ນການເອີຣິດ `del(seed)` ແບບອະຕອມມິກ ແລະ ກວດສອບພິກັດການຄລິກ
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: ສົ່ງຄືນ `Target` ທັງໝົດ (ຈຸດສູນກາງ ແລະ ລັດສະໝີການຕົກລົງໄດ້) ຕາມອັລກອຣິດມການຈັດເລື່ອນແບບກຳນົດຄ່າໄດ້ ແລະ ກວດວ່າພິກັດຕົກລົງໄດ້ຫຼືບໍ່
- `generate_round(cfg, salt, seed, round_idx)`: ແຮນເດີພາບ `Round` ໜຶ່ງຮອບ ແລະ ຄຳແນະນຳ SVG ແບບເອກະລາດ

### ຄ່າຄົງທີ່ ແລະ ຂໍ້ຜິດພາດ

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: ຂໍ້ຈຳກັດຂອງ salt, seed, ເວລາໃຊ້ງານໂດຍປົກກະຕິ, ຈຳນວນ seed ສູງສຸດທີ່ເກັບໄວ້ໂດຍປົກກະຕິ ແລະ ຈຳນວນຮອບສູງສຸດ
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, ມີເມທັດ `message()`

## ການອອກແບບສະຖາປັດຕະຍະກຳ

- ການສ້າງຄີແບບກຳນົດຄ່າໄດ້: ໃຊ້ `hash_uint64_block` ຂອງ [blake3](https://github.com/anydb-run/api/tree/main/blake3) ເພື່ອສ້າງ seed ໃນ scalar register ໂດຍບໍ່ມີການຈັດສັນ, ປະສານກັບ `WyRand` ເພື່ອຮັບປະກັນວ່າພິກັດການຕົກລົງໄດ້ຈະກົງກັນຂ້າມທຸກ backend
- ພື້ນຫຼັງແສງທ້ອງຟ້າ ແລະ ການປະມວນຜົນອະນຸພາກເປັນກຸ່ມ: ການແຈກຢາຍອະນຸພາກໃຊ້ການຄຳນວນລ່ວງໜ້າສ່ວນ phase ຂອງ sine ແລະ cosine ໃນຮູບແບບ struct-of-arrays, backend Native ໃຊ້ C/SIMD extensions ເພື່ອເລັ່ງການແຕ້ມແສງທ້ອງຟ້າ ແລະ ການປະສົມຈຸດແສງແບບບໍ່ມີ branch ຂອງ ARM64 NEON ແລະ x86_64 AVX2, backend ອື່ນໆຈະດຳເນີນການໃນເສັ້ນທາງ scalar ຫຼື SWAR ແລະ ຕັດອອກບໍລິເວນທີ່ບໍ່ເຫັນໄດ້ຕາມ bounding box

## ການປະເມີນປະສິດທິພາບ

${ ./bench.md }

ໂປຣແກຣມ benchmark ແລະ ການວິເຄາະເວລາທີ່ໃຊ້ຢູ່ໃນ [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
