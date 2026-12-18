# bench

Subpaketlar o‘rtasida umumiy foydalaniladigan unumdorlik mikrobenchmark yordamchi kutubxonasi; moslashuvchan medianali taymer, deterministik test ma’lumotlari konstruktori va JSON ko‘rsatkich formatlash vositasini taqdim etadi; Native, Wasm, Wasm-GC hamda JS maqsadlarini qo‘llab-quvvatlaydi.

## Foydalanish misoli

`moon.pkg` ga kiritish:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Moslashuvchan medianali taymer yordamida sinxron va asinxron yadro operatsiyalarining sarf vaqtini o‘lchash hamda yagona tuzilgan ko‘rsatkichlarni chiqarish:

```moonbit
// Deterministik kirish slice’ini tayyorlab moslashuvchan mikrobenchmark taymerini ishga tushirish
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Bayt o‘tkazish qobiliyati formatida JSON ko‘rsatkichlarini chiqarish
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Interfeys tushuntirishlari

### Moslashuvchan medianali taymer

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: bitta isitish bosqichi yoki vaqt budjeti orqali iteratsiyalar sonini kalibrlab, `(median_us, xor_sink)` ni qaytaradi
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: asinxron yuklamaning har bir davridagi medianali mikrosekund vaqtini o‘lchaydi

### Deterministik ma’lumotlar va JSON ko‘rsatkichlari

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: benchmark testlari bo‘ylab takrorlanadigan soxta tasodifiy bayt ketma-ketligini yaratadi
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: standart benchmark natijalari uchun JSON obyektini tuzadi

Manba kodi va testlar [bench](https://atomgit.com/anydb/api/tree/main/bench) da ko‘rsatilgan.
