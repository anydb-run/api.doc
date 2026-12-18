# demo/native

Điểm truy cập backend HTTP gốc của ứng dụng mẫu, cung cấp định tuyến giao diện RPC nhị phân, endpoint mã xác minh và hỗ trợ tham số vận hành tiến trình gốc (không lưu trữ tệp tĩnh).

Khi khởi động, dịch vụ gọi [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) để đăng ký hook thăm dò, qua đó chạy trong môi trường gốc logic thăm dò chuyển vùng dự phòng PostgreSQL và Valkey tương thích với [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Để phối hợp gỡ lỗi frontend (ví dụ `Captcha.hix`), hãy chạy `bun dev` trong `~/rs/any/webc` và sử dụng cùng với dịch vụ backend này đang lắng nghe trên cổng `18762` theo mặc định.

## Các mục cấu hình

Kiểm soát địa chỉ lắng nghe và đích kết nối backend thông qua biến môi trường:

- `HOST` và `PORT`: máy chủ và cổng lắng nghe, mặc định là `127.0.0.1` và `18762`

- `PG_URL` và `VK_URL`: chuỗi kết nối PostgreSQL / Valkey tùy chọn, hỗ trợ phân tách nhiều địa chỉ nút ngang hàng bằng dấu phẩy

- `REUSE_PORT` và `PIN_CPU`: công tắc tái sử dụng cổng và số hiệu lõi CPU để ràng buộc

- `CTRL_UDS` và `READY_FILE`: đường dẫn socket điều khiển và tệp thông báo sẵn sàng, để tập lệnh kiểm thử đồng bộ chờ dịch vụ khởi động

## Xây dựng và kiểm thử

```sh
# Biên dịch và khởi động backend gốc (mặc định lắng nghe tại http://127.0.0.1:18762)
moon run --target native demo/native

# Chạy kiểm thử end-to-end bao phủ demo/native và demo/cf
bun test ./demo/test.js
```
