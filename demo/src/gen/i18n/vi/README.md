# demo/app/gen

Gói glue tự động được tạo bởi [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) cho ứng dụng mẫu, dùng để phân phát route RPC và mã hóa/giải mã tham số; vui lòng không chỉnh sửa thủ công.

Tổng hợp tất cả các hàm bất đồng bộ công khai trong [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) và [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), cung cấp các hằng số ID hàm số ổn định, bộ thích ứng điểm cuối máy chủ và hàm gắn kết một chạm.

## Tạo lại

Sau khi sửa đổi định nghĩa giao diện dưới `demo/app/api`, chạy trình tạo mã để làm mới gói này và các khai báo phía trước:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Giao diện xuất

- `mount(router, cfg?)`: Gắn các route `PUT /todo` và `PUT /probe` vào `@srv.Router` và trả về router
- `todo_service(cfg?)` / `probe_service(cfg?)`: Lần lượt tạo thực thể `@core.RpcService` tương ứng cho từng nhóm
- `TodoHandler` / `ProbeHandler`: Các kiểu bộ phân phát tĩnh triển khai `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Các hằng số ID hàm `UInt32` tương ứng với từng quy trình từ xa
