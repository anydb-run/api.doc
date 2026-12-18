# http/bench/tcp

តាងប្រៀបធៀបប្រសិទ្ធភាពបញ្ជូនទិន្នន័យម៉ាស៊ីនមេ TCP loopback របស់ HTTP/1.1 ដោយប្រៀបធៀប [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ដែលអភិវឌ្ឍដោយខ្លួនឯង ជាមួយ `moonbitlang/core/async/http` ផ្លូវការ ក្រោមការតេស្តសម្ពាធចម្របចម្រះលើ loopback ក្នុងម៉ាស៊ីនដដែល។

តាងប្រៀបធៀបកម្រិតអង្គចងចាំ សូមមើល [http/bench](https://github.com/anydb-run/api/tree/main/http/bench)។

## របៀបដំណើរការ

តាងប្រៀបធៀបនេះគាំទ្រតែគោលដៅ Native ប៉ុណ្ណោះ អាចដំណើរការដោយផ្ទាល់ ឬប្រើស្គ្រីបសរុប ដើម្បីបង្ហាញលទ្ធផលប្រៀបធៀបប្រសិទ្ធភាពបញ្ជូនទិន្នន័យ៖

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## មុខវិធីវាយតម្លៃ

- `tcp_get_c1_300`៖ សុំ `GET /health` ជាបន្តបន្ទាប់តាមរយៈការតភ្ជាប់រក្សាទុកមួយ
- `tcp_get_c16_1600`៖ សុំ `GET /health` តាមរយៈការតភ្ជាប់រក្សាទុកច្រើន ដំណើរការទាំងស្របគ្នា
- `tcp_put128_c16_1600`៖ បញ្ជូនសុំ `PUT /echo` ដែលមានបន្ទុកទិន្នន័យ 128 បាយត តាមរយៈការតភ្ជាប់រក្សាទុកច្រើន ដំណើរការទាំងស្របគ្នា
