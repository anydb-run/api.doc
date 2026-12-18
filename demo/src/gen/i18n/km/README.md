# demo/app/gen

វគ្គកូដភ្ជាប់សម្រាប់បំបែកផ្លូវ RPC និងកូដ/ដកកូដប៉ារ៉ាម៉ែត្រ ដែលត្រូវបានបង្កើតដោយស្វ័យប្រវត្តិដោយ [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) សម្រាប់កម្មវិធីត្រាប់តាម។ សូមកុំកែសម្រួលដោយដៃ។

ប្រមូលផ្តុំអនុគមន៍អស៊ីនគ្រប់មុខដែលបើកចំហនៅក្នុង [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) និង [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ដោយផ្តល់នូវថេរ ID អនុគមន៍លេខដែលមានស្ថិរភាព អាដាប់ទ័រចំណុចបញ្ចប់ផ្នែកម៉ាស៊ីនមេ និងអនុគមន៍ដំឡើងដោយចុចមួយដង។

## បង្កើតឡើងវិញ

បន្ទាប់ពីកែសម្រួលការកំណត់ចំណុចប្រទាក់នៅក្រោម `demo/app/api` សូមដំណើរការឧបករណ៍បង្កើតកូដដើម្បីធ្វើបច្ចុប្បន្នភាពវគ្គកូដនេះ និងការប្រកាសផ្នែកមុខ៖

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## រួចចេញនូវចំណុចប្រទាក់

- `mount(router, cfg?)`៖ ដំឡើងផ្លូវ `PUT /todo` និង `PUT /probe` ទៅលើ `@srv.Router` ហើយប្រគល់រ៉ោតទ័រត្រឡប់មកវិញ
- `todo_service(cfg?)` / `probe_service(cfg?)`៖ បង្កើតអ៊ីនស្តង់ស៍ `@core.RpcService` សម្រាប់ក្រុមដែលត្រូវគ្នា រៀងៗខ្លួន
- `TodoHandler` / `ProbeHandler`៖ ប្រភេទឧបករណ៍បំបែកថេរដែលអនុវត្ត `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`៖ ថេរ ID អនុគមន៍ប្រភេទ `UInt32` សម្រាប់ប្រតិបត្តិការពីចម្ងាយនីមួយៗ
