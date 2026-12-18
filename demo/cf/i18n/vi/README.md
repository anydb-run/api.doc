# demo/cf

Ví dụ backend dựa trên [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) để chạy RPC nhị phân và giao diện mã xác thực trên Cloudflare Workers Wasm-GC, đồng thời dùng `cloudflare:sockets` thăm dò các nút PostgreSQL và Valkey (không phục vụ tệp tĩnh).

Yêu cầu động được đưa vào coroutine MoonBit thông qua cầu nối callback không JSPI, thực hiện định tuyến nghiệp vụ nhất quán với điểm vào native và failover đa nút.

Để liên thông phía trước (ví dụ `Captcha.hix`), hãy chạy `bun dev` trong `~/rs/any/webc`, phối hợp với `bun demo/cf/dev.js` mặc định nghe trên cổng `18762`.

## Kiến trúc và tái sử dụng

- Thư viện thích ứng probe đa mục tiêu [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): đóng gói logic phân tích `PG_URL` và `VK_URL` cùng dò đa nút, để ví dụ này và [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) cùng gọi
- Lớp kết nối điểm vào [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): khi khởi tạo mô-đun đăng ký `@cf_sock.init_cf_sockets()`, `@demo_db.register()` và nhà máy định tuyến, đồng thời xuất `cf_on` và `http_start` cho máy chủ
- Điểm vào cầu nối socket [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): gắn `cloudflare:sockets` trên nền tảng cầu nối HTTP thuần, do [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) chuyển tiếp trực tiếp yêu cầu đến tầng cầu nối
- Tập lệnh chung và hỗ trợ kiểm thử: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) chịu trách nhiệm mã hóa/giải mã khung nhị phân và phân tích định danh hàm, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) lắp ráp thư mục chạy `workerd`, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) cung cấp dịch vụ mô phỏng cục bộ

## Tối ưu hiệu năng và dung lượng

- Chỉ lệnh SIMD128 nội tuyến: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) kích hoạt [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) trên mục tiêu `wasm` và `wasm-gc`, tận dụng chỉ lệnh vector `@simd` để tăng tốc truy xuất byte trong bộ đệm
- Cài đặt trước tối ưu thống nhất: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) và [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) duy trì tập tính năng được Cloudflare Workers hỗ trợ, đồng thời được [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) và [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) kích hoạt mặc định
- Cân bằng cắt giảm bản phát hành và gỡ lỗi: build Release kích hoạt `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` và `--strip-*` để loại bỏ đoạn gỡ lỗi; build Debug dùng `-O1 -g` để giữ ký hiệu gỡ lỗi, tập lệnh hỗ trợ ghi đè mức tối ưu bằng `--opt`
- Tối ưu chuỗi giai đoạn liên kết: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) bật `use-js-builtin-string` và `imported-string-constants`, kết hợp `wasm_esm_integration_builtins` để giảm dung lượng cầu nối chuỗi

## Hướng dẫn cấu hình

- Tên Worker mục tiêu: xuất `CF_NAME` trong `demo/cf/conf/cf/CF.js` cục bộ, hoặc ghi đè bằng biến môi trường `CF_WORKER_NAME`; nếu chưa cấu hình thì quay về [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- Thông tin xác thực giao diện: xuất `CF_TOKEN` và `CF_ID` trong `~/.config/token/cf.js`
- Phát hiện cơ sở dữ liệu và bộ nhớ đệm: thiết lập `PG_URL`, `VK_URL` trong `demo/cf/conf/cf/env.js` hoặc biến môi trường, nhiều nút ngang hàng cách nhau bằng dấu phẩy tiếng Anh, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) sẽ nhận diện chúng thành `secret_text` để tải lên và liên kết

```sh
# Ví dụ chuỗi kết nối đa nút
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Chạy và triển khai

```sh
# Chạy thử nghiệm đầu-cuối phủ demo/native và demo/cf (kiểm tra SIMD128, RPC, mã xác thực và failover)
bun test ./demo/test.js

# Khởi động dịch vụ phát triển workerd cục bộ (mặc định nghe http://127.0.0.1:18762)
bun demo/cf/dev.js

# Biên dịch sản phẩm với mức tối ưu Debug và Release riêng biệt
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Đóng gói tối ưu, tải lên triển khai đến Cloudflare Workers và chạy kiểm tra trực tuyến
bun demo/cf/dist.js
```
