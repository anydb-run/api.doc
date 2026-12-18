# http/bench

ឈុតតេស្តមីក្រូសម្រាប់ប្រៀបធៀប មាសភាគមូលដ្ឋាននៃពិធីការ HTTP ខ្សែសង្វាក់មីដឺវែរ និងសេវាប៉ាយបូលីន HTTP/1.1 ដើម្បីវាស់វែងរយៈពេលដែលចំណាយលើការវិភាគស្វ៊ីសក្បាលសំណើ ការចែកចាយរ៉ូត និងការដំណើរការតភ្ជាប់ប៉ាយបូលីនក្នុងអង្គចងចាំ។

គ្របដណ្ដប់លើ [http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) និង [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)។ សម្រាប់ការប្រៀបធៀប TCP តាមរយៈការតភ្ជាប់វិលត្រឡប់ជាក់ស្ដែង សូមមើល [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp)។

## របៀបដំណើរការ

ដំណើរការតេស្តមីក្រូ HTTP កម្រិតអង្គចងចាំក្រោម Native ឬ Wasm-GC៖

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

ដំណើរការតេស្តមីក្រូ Native និង Wasm-GC ព្រមទាំងតេស្តប្រៀបធៀប TCP វិលត្រឡប់ដោយបញ្ជាតែមួយ៖

```bash
bun ./http/bench/script/run.js
```

## ប្រភេទតេស្ត

- `headers_get_set_64`៖ ប្រតិបត្តិករស្វែងរក កំណត់ និងលុប `Headers` ដែលមិនពិចារណាលើអក្សរធំ-តូច
- `cookie_get_multi_64`៖ `@base.cookie_get` ដកស្រង់វាលដែលបានកំណត់ពីស្វ៊ីសក្បាលសំណើ `Cookie` ដែលមានគូគន្លឹះ-តម្លៃច្រើន
- `router_mw_put_16`៖ ការចែកចាយរ៉ូត `PUT` ដោយ `Router` ដែលឆ្លងកាត់ស្តេកមីដឺវែរ `Cors`、`RealIp` និង `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`៖ ការដំណើរការសំណើ `GET` និង `PUT` ប៉ាយបូលីន HTTP/1.1 ដោយ `@h1.serve_conn` លើប៉ាយបូលីនក្នុងអង្គចងចាំ
