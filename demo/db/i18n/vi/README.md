# demo/db

Thư viện thích ứng dò tìm cơ sở dữ liệu và bộ đệm hỗ trợ các mục tiêu `native`, `wasm` và `wasm-gc`, dùng để loại bỏ đoạn mã kết nối trùng lặp giữa dịch vụ cục bộ trên dòng lệnh và điểm vào của hàm biên.

Thư viện này đăng ký việc thiết lập kết nối và dò tìm các nút đối đẳng của PostgreSQL và Valkey vào [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), giúp gói nghiệp vụ cốt lõi không còn phụ thuộc vào bất kỳ client cơ sở dữ liệu nào.

## Cách sử dụng và giao diện

Sau khi đưa vào trong `moon.pkg` của gói điểm vào máy chủ, chỉ cần đăng ký một lần trong giai đoạn khởi động dịch vụ:

```moonbit
// Đăng ký các hook dò tìm cơ sở dữ liệu và bộ đệm khi khởi tạo dịch vụ
@demo_db.register()

// Cũng có thể truyền trực tiếp chuỗi kết nối (hỗ trợ nhiều địa chỉ nút đối đẳng phân tách bằng dấu phẩy) để thực hiện dò tìm
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

Các giá trị trả về của giao diện được quy ước như sau:

- Nếu đầu vào trống hoặc toàn bộ các mục đều là khoảng trắng, trả về `"skipped"`

- Phân tích lần lượt tất cả các nút đối đẳng và gọi `@pg.PeerClient::connect` (thực thi `SELECT version()`) hoặc `@vk.PeerClient::connect` (thực thi `@vk.ping`); nếu nút đầu tiên không thể kết nối, tự động chuyển sang các nút tiếp theo

- Nếu dò tìm thành công, trả về `"ok: <văn bản máy chủ trả về>"`; nếu thất bại, trả về `"err: <thông báo lỗi>"`

Các tham số kết nối khác (như TLS, thời gian chờ và xác thực) được tái sử dụng từ các bộ phân tích URI của [pg](https://atomgit.com/anydb/api/tree/main/pg) và [vk](https://atomgit.com/anydb/api/tree/main/vk).
