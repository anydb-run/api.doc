# hix/bench

ឈុតតេស្តប្រៀបធៀបប្រសិទ្ធភាពមីក្រូ និងការកំណត់កាលវិភាគពីចុងមួយទៅចុងមួយសម្រាប់ក្របខណ្ឌ RPC `hix` ដែលគ្របដណ្ដប់លើការកូដ និងដេកូដព្រូតូកូលខ្សែ ការកូដ Cookie និងការចែកចាយសំណើពីភាគីម៉ាស៊ីនដោយស្របគ្នា ព្រមទាំងប្រៀបធៀបជាមួយការអនុវត្តយោង `hix` ដើមរបស់ Rust។

សមាសភាគស្នូលមាននៅក្នុង [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) និង [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)។

## វិធីដំណើរការ

ដំណើរការបន្ទះស្តង់ដារ release ក្រោម Native ឬ Wasm-GC៖

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

ដំណើរការបន្ទះស្តង់ដារពេញលេញសម្រាប់ Native, Wasm-GC និងក្រុមប្រៀបធៀប Rust ហើយបង្ហាញសេចក្ដីសង្ខេប៖

```bash
bun ./hix/bench/script/run.js
```

## ប្រភេទតេស្ត

- `frame_encode_16` / `frame_encode_into_16`៖ ការកូដផ្ទាំងឆ្លើយតបជាកញ្ចប់ដោយឯករាជ្យ និងការកូដដោយប្រើប៊ូហ្វ័រដដែល
- `frame_decode_16` / `frame_decode_view_16`៖ ការដេកូដផ្ទាំងឆ្លើយតបជាកញ្ចប់ទាំងអស់ និងការធ្វើដំណើរតាមទស្សនៈដែលមិនប្រើការចម្លងទិន្នន័យ
- `call_li_roundtrip_8`៖ ការកូដ និងដេកូដ `icode` សំណើជាកញ្ចប់របស់ `CallLi` ព្រមទាំងការផ្ទៀងផ្ទាត់ប៉ារ៉ាម៉ែត្រទៅមក
- `b64url_roundtrip_64`៖ បរិមាណការកូដ និងដេកូដ base64url សម្រាប់ Cookie ឧបករណ៍
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`៖ ការកំណត់កាលវិភាគពីចុងមួយទៅចុងមួយសម្រាប់ការហៅមួយលើក ការហៅជាកញ្ចប់ដោយស្របគ្នា និងការផ្ញើលំហូរពីភាគីម៉ាស៊ីន
- `cookie_i_existing`៖ រយៈពេលនៃខ្សែសង្វាក់ RPC ពេញលេញដោយភ្ជាប់ middleware `CookieI` ហើយផ្ទុក Cookie ឧបករណ៍ស្របច្បាប់
