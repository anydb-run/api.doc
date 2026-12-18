# hix/gen

Trình tạo mã RPC `hix`, tự động sinh mã phân phối route MoonBit và stub gọi JS/TS phía frontend từ mã nguồn API phía server.

Quét các interface `pub async fn` và kiểu dữ liệu `#icode._` của MoonBit trong thư mục được chỉ định, tự động gán và lưu trữ bền vững các ID hàm dạng số ổn định (giữ lại placeholder cho các hàm đã xóa), đồng thời tạo ra bộ mã hóa/giải mã `icode`, bộ thích ứng `RpcHandler` phía server và khai báo kiểu phía frontend.

Tham khảo runtime phía server tại [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), định nghĩa giao thức tại [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Cách chạy

Công cụ này chỉ chạy trên target Native được build, chỉ định thư mục quét và đường dẫn đầu ra qua tham số dòng lệnh:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Giải thích các tham số dòng lệnh thường dùng:

- `--api <dir>`: thư mục gốc của nhóm API cần quét, mặc định là `api`
- `--gen <dir>`: thư mục đầu ra cho mã phân phối MoonBit được tạo, mặc định là `gen`
- `--js <dir>`: thư mục mã client JS và `.d.ts` được tạo, mặc định là `web/ui`
- `--pkg-prefix <mod/path>`: tiền tố module đầy đủ của gói nhóm API (bắt buộc, ví dụ `anydb/api/demo/app/api`)
- `--write-pkg`: ghi đè bắt buộc `<gen>/moon.pkg` (mặc định chỉ tạo khi tệp này chưa tồn tại)
- `-h` / `--help`: in hướng dẫn sử dụng dòng lệnh

## Quy ước quét và sản phẩm tạo ra

### Vai trò tham số được nhận dạng

Trình tạo tự động tiêm ngữ cảnh runtime hoặc giải mã tham số trực tuyến dựa trên kiểu tham số của `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: tiêm ngữ cảnh request và trình xử lý ghi header/Cookie của response (khi khai báo `SetCookie` hoặc `SetHeader` sẽ tự động đánh dấu `writes_head: true`)
- `@core.StreamTx[T]`: đánh dấu hàm là endpoint dạng stream (`is_stream: true`) và bao bọc trình gửi stream
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: tiêm trình trích xuất bất đồng bộ theo yêu cầu và tạo liên kết xác thực hoặc mã xác minh tương ứng ở phía frontend
- Các tham số thông thường còn lại: xử lý như tham số đầu vào trực tuyến và tạo bộ giải mã `icode` tương ứng

### Giải thích tệp được tạo ra

- `<api>/<group>/*.icode.mbt`: tạo bộ mã hóa/giải mã cho các kiểu được đánh dấu `#icode._` trong mã nguồn API
- `<gen>/func.mbt`: lưu trữ bền vững ánh xạ hằng số `FUNC_<GROUP>_<FUNC>` và chú thích placeholder lịch sử `// removed: ...`
- `<gen>/<group>.mbt` và `<gen>/<group>.icode.mbt`: triển khai `RpcHandler`, trình xây dựng service và bộ giải mã đa tham số cho từng nhóm
- `<gen>/mount.mbt` và `<gen>/moon.pkg`: hàm `mount` gắn một chạm tất cả route `PUT /<group>` và danh sách phụ thuộc của gói
- `<js>/<Group>.hix/api.js` và `api.d.ts`: bộ mã hóa/giải mã `icode` và interface gọi phía frontend được xuất theo từng nhóm
