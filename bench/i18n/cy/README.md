# bench

Llyfrgell gymorth ar gyfer microfeini prawf perfformiad a rennir rhwng is-bacl, sy'n darparu timer canolig addasol, adeiladydd data profi pendant a phrifstrwythwch metrigau JSON, ac sy'n cefnogi targetiau Native, Wasm, Wasm-GC a JS.

## Enghraifft o ddefnydd

Yn `moon.pkg`, ymgorfforwch:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Defnyddiwch y timer canolig addasol i fesur amser gweithredu'r craidd mewn modd cydamserol ac anghydamserol, a allbynnwch fetrigau strwythuredig unffurf:

```moonbit
// Paratowch slis mewnffordd pendant a gweithredwch y microfeini prawf addasol
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Allbynnwch fetrigau JSON yn y fformat trawsnewid fesul bait
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Esboniad o'r rhyngwyneb

### Timer canolig addasol

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: trwy un cynnesiad neu gyfaddarebu cyllid amser, cyfaddawdu nifer yr iteriadau a dychwelyd `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mesur amser mesur canolig mewn microilenni ym mhob rownd o'r llwyth gwaith anghydamserol

### Data pendant a metrigau JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: cynhyrchu dilyniannau baitau gwyneb hap y gellir eu hail-gynhyrchu ar draws profion microfeini
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: adeiladu gwrthrychau JSON safonol ar gyfer canlyniadau profion microfeini

Gweler [bench](https://atomgit.com/anydb/api/tree/main/bench) am y cod ffynhonnell a'r profion.
