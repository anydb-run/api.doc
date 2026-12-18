# http/bench/tcp

Thang đo so sánh thông lượng máy chủ TCP loopback HTTP/1.1, thực hiện kiểm tra tải đồng thời trên chính máy cục bộ để so sánh hiệu năng phía máy chủ giữa thư viện tự phát triển [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) và thư viện chính thức `moonbitlang/core/async/http`.

Micro-benchmark cấp bộ nhớ xem tại [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Cách chạy

Thang đo này chỉ hỗ trợ mục tiêu Native, có thể chạy trực tiếp hoặc thông qua tập lệnh tổng hợp để xuất kết quả so sánh thông lượng:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Các hạng mục đánh giá

- `tcp_get_c1_300`: Yêu cầu liên tục `GET /health` qua một kết nối duy trì
- `tcp_get_c16_1600`: Yêu cầu `GET /health` qua nhiều kết nối duy trì đồng thời
- `tcp_put128_c16_1600`: Yêu cầu echo `PUT /echo` với tải 128 byte qua nhiều kết nối duy trì đồng thời
