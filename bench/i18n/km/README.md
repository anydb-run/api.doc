# bench

បណ្តុំឧបករណ៍ជំនួយសម្រាប់ការវាស់ស្ទង់ប្រសិទ្ធភាពមីក្រូ ដែលចែករំលែកគ្នាក្នុងចំណោមប៉ាក់រង ផ្តល់ម៉ោងវាស់ពេលមធ្យមនិយមដែលអាចសម្របខ្លួន ឧបករណ៍បង្កើតទិន្នន័យតេស្តដែលកំណត់ជាក់លាក់ និងឧបករណ៍រៀបចំទម្រង់សូចនាក់ JSON គាំទ្រគោលដៅ Native Wasm Wasm-GC និង JS។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

ប្រើម៉ោងវាស់ពេលមធ្យមនិយមដែលអាចសម្របខ្លួន ដើម្បីវាស់រយៈពេលដែលខ្វែងស៊ីនគ្រូ និងខ្វែងអស៊ីនគ្រូចំណាយ ហើយបញ្ចេញសូចនាក់រចនាសម្ព័ន្ធដែលមានស្តង់ដារតែមួយ៖

```moonbit
// ត្រៀមស្លាយស់ទិន្នន័យដែលកំណត់ជាក់លាក់ ហើយដំណើរការការវាស់ពេលមីក្រូដែលអាចសម្របខ្លួន
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// បញ្ចេញសូចនាក់ JSON តាមទម្រង់បរិមាណទិន្នន័យដែលផ្ទេរបានក្នុងមួយបៃត់
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ការពិពណ៌នាអំពីចំណុចប្រាស់

### ការវាស់ពេលមធ្យមនិយមដែលអាចសម្របខ្លួន

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`៖ កំណត់ចំនួនវគ្គដោយការកម្តៅម្តង ឬការកែតម្រូវតាមថវិកាពេលវេលា ហើយបង្ហាញ `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`៖ វាស់រយៈពេលមីក្រូវិនាទីមធ្យមនិយមក្នុងមួយវគ្គ សម្រាប់បន្ទុកការងារអស៊ីនគ្រូ

### ទិន្នន័យដែលកំណត់ជាក់លាក់ និងសូចនាក់ JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`៖ បង្កើតលំដាប់បៃត់ក្លែងធ្វើ ដែលអាចបង្កើតឡើងដដែលក្នុងការវាស់ស្ទង់ផ្សេងៗ
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`៖ បង្កើតវត្ថុ JSON សម្រាប់លទ្ធផលវាស់ស្ទង់ស្តង់ដារ

ឃើញកូដប្រភព និងការតេស្តនៅ [bench](https://atomgit.com/anydb/api/tree/main/bench)។
