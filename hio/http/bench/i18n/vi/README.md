# http/bench

Bộ công cụ vi đo lường cơ bản cho các thành phần giao thức HTTP, pipeline middleware và dịch vụ pipeline HTTP/1.1, dùng để đo thời gian xử lý phân tích header yêu cầu, phân phối định tuyến và kết nối pipeline bộ nhớ.

Bao gồm [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) và [http/h1](https://github.com/anydb-run/api/tree/main/http/h1). Để xem so sánh TCP loopback thực tế, tham khảo [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Cách chạy

Chạy vi đo lường HTTP cấp bộ nhớ dưới môi trường Native hoặc Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Chạy một lệnh duy nhất để thực hiện vi đo lường Native, Wasm-GC và bài kiểm tra so sánh TCP loopback:

```bash
bun ./http/bench/script/run.js
```

## Các hạng mục đánh giá

- `headers_get_set_64`: Thao tác truy vấn, thiết lập và xóa `Headers` không phân biệt chữ hoa chữ thường
- `cookie_get_multi_64`: `@base.cookie_get` trích xuất trường chỉ định từ header yêu cầu `Cookie` có nhiều cặp khóa-giá trị
- `router_mw_put_16`: Phân phối định tuyến `PUT` của `Router` qua ngăn xếp middleware gồm `Cors`, `RealIp` và `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: Xử lý yêu cầu `GET` và `PUT` theo cơ chế pipeline HTTP/1.1 của `@h1.serve_conn` trên pipeline bộ nhớ
