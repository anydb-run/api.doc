# bench

Дэдэглэгүүдийн хооронд хуваарилах үр ашигын микро-базн хэмжилтийн туслах сан, өөрөө тохиолох медиан хугацаа хэмжигч, тогтоосон тестийн өгөгдөл бүтээгч болон JSON хэмжигдэхүүн форматчлалын хэрэгсэл агуулсан, Native, Wasm, Wasm-GC болон JS зэрэг зорилтуудыг дэмждэг。

## Хэрэглээний жишээ

`moon.pkg`-д оруулах:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Өөрөө тохиолох медиан хугацаа хэмжигчээр синк ба асинк керний зарцуулалтыг хэмжиж, нэгдсэн бүтцэтэй хэмжигдэхүүн гаргах:

```moonbit
// Тогтоосон оролдлагын хэсгийг бэлдэж өөрөө тохиолох микро-базн хэмжилт гүйцэтгэх
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Байтын нүүрслэлтийн хэлбэрээр JSON хэмжигдэхүүн гаргах
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Интерфейсийн тайлбар

### Өөрөө тохиолох медиан хугацаа хэмжилт

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Нэг удаагийн дуслал эсвэл хугацааны хувааржаар итерацийн тоог тохируулж `(median_us, xor_sink)` буцаах
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Асинк ачааллын дугаар бүрийн медиан микро-секунд хугацааг хэмжих

### Тогтоосон өгөгдөл ба JSON хэмжигдэхүүн

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Базн хэмжилтүүдийн хооронд давтана боломжтой нөөцлөн санамсаргүй байтын дараалал бүтээх
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Стандарт базн үр дүнгийн JSON объектийг бүтээх

Эх коод болон тестийг [bench](https://atomgit.com/anydb/api/tree/main/bench)-д хараарай。
