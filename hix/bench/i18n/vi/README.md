# hix/bench

Bộ công cụ kiểm thử vi chuẩn khung RPC `hix` và hiệu năng điều phối đầu-cuối, bao gồm mã hóa/giải mã giao thức wire, mã hóa Cookie và phân phối yêu cầu đồng thời phía máy chủ, đồng thời so sánh với bản tham chiếu `hix` native Rust.

Các thành phần cốt lõi xem tại [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) và [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Cách chạy

Chạy benchmark release dưới Native hoặc Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Chạy toàn bộ benchmark cho Native, Wasm-GC và nhóm đối chứng Rust, sau đó xuất kết quả tổng hợp:

```bash
bun ./hix/bench/script/run.js
```

## Hạng mục đánh giá

- `frame_encode_16` / `frame_encode_into_16`: Mã hóa độc lập và mã hóa tái sử dụng buffer cho khung phản hồi theo lô
- `frame_decode_16` / `frame_decode_view_16`: Giải mã toàn bộ và duyệt view không sao chép cho khung phản hồi theo lô
- `call_li_roundtrip_8`: Mã hóa/giải mã `icode` và kiểm tra tham số hai chiều cho yêu cầu theo lô `CallLi`
- `b64url_roundtrip_64`: Thông lượng mã hóa/giải mã base64url cho Cookie thiết bị
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: Điều phối đầu-cuối cho một lần gọi đơn, gọi theo lô đồng thời và đẩy luồng phía máy chủ
- `cookie_i_existing`: Thời gian hoàn tất chuỗi RPC đầy đủ khi gắn middleware `CookieI` và mang theo Cookie thiết bị hợp lệ
