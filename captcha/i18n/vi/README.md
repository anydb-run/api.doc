# captcha

Thư viện tạo và xác minh CAPTCHA dạng hạt lưu quang nhấp chọn, đồng thời hỗ trợ các mục tiêu Native, Wasm, Wasm-GC và JS.

Hình ảnh thử thách được kết xuất thành hoạt ảnh WebP động, bên trong dựa vào [webp](https://github.com/anydb-run/api/tree/main/webp) để hoàn tất mã hóa hoạt ảnh có tổn hao, đồng thời thông qua [blake3](https://github.com/anydb-run/api/tree/main/blake3) thực hiện tạo khóa xác định và dùng luồng giả ngẫu nhiên WyRand để đảm bảo vùng trúng không trạng thái nhất quán với từng tọa độ trong bản triển khai Rust.

## Ví dụ sử dụng

Nhập trong `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

Tạo CAPTCHA, kết xuất gợi ý tương tác, đồng thời lưu trữ bất đồng bộ và xác minh lượt nhấp của người dùng:

```moonbit
// Cách thức hàm thuần không I/O (phù hợp với trường hợp host tự kiểm soát lưu trữ bất đồng bộ)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Host ghi bất đồng bộ vào bộ lưu trữ, khi xác minh thì xóa seed một cách nguyên tử, sau đó đối chiếu tọa độ nhấp
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Cách thức Store bất đồng bộ (hỗ trợ coroutine tạm dừng để kết nối bộ lưu trữ backend)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Tạo thử thách và ghi bất đồng bộ vào store (kèm thời gian hết hạn cấp giây ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips là đồ hình gợi ý SVG theo thứ tự, ch.rounds[0].webp là luồng byte WebP động

// Khi xác minh sẽ kích hoạt tiêu thụ bằng del(seed) nguyên tử, sau khi xác minh thành công thì thu hồi seed
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

Sử dụng hàm độc lập để suy ra vùng trúng hoặc tạo thử thách một vòng:

```moonbit
// Chỉ suy ra điểm xác minh, không thực hiện kết xuất hình ảnh
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Kết xuất độc lập đồ hình tương tác và WebP động của vòng được chỉ định
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Mô tả giao diện

### Giao ước lưu trữ bất đồng bộ

- `Store`: đặc trưng lưu trữ trạng thái thử thách một lần bất đồng bộ bằng coroutine, bao gồm `async fn put(Self, Bytes, ttl_s~ : Int32)` (ghi seed và thời gian hết hạn cấp giây) và `async fn del(Self, Bytes) -> Bool` (xóa nguyên tử và trả về seed có hợp lệ hay không)
- `MemStore(max_entries?, now_ms?)`: bản triển khai tham chiếu `Store` ánh xạ bộ nhớ, hỗ trợ giới hạn số mục tối đa và callback đồng hồ tùy chỉnh

### Điểm vào tạo và xác minh

- `Config` / `Config::default()`: cấu hình chiều rộng và chiều cao canvas, chất lượng mã hóa, thời gian hết hạn, số vòng và dung sai trúng
- `create_challenge(cfg, salt, seed)`: hàm thuần không I/O, tạo `Challenge` chứa tất cả các vòng
- `verify_clicks(cfg, salt, seed, clicks)`: hàm thuần không I/O, xác minh tọa độ nhấp và trạng thái trúng vùng tròn mà không cấp phát thêm
- `Captcha(store, salt, config?)`: liên kết salt triển khai `salt`, cấu hình tùy chọn `Config` và backend lưu trữ, đồng thời xác minh tham số
- `Captcha::create_with_seed(seed)`: tạo `Challenge` bất đồng bộ và ghi vào `store` thông qua `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: kích hoạt lệnh gọi tiêu thụ `del(seed)` nguyên tử và xác minh tọa độ nhấp
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: trả về tất cả `Target` (tâm và bán kính trúng) theo thuật toán bố cục xác định, đồng thời xác định tọa độ có trúng hay không
- `generate_round(cfg, salt, seed, round_idx)`: kết xuất độc lập hình ảnh `Round` và gợi ý SVG của một vòng

### Hằng số và lỗi

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: ràng buộc về độ dài salt, độ dài seed, thời gian hiệu lực mặc định, số lượng seed lưu đệm tối đa mặc định và số vòng tối đa
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)`, cung cấp phương thức `message()`

## Thiết kế kiến trúc

- Tạo khóa mật mã xác định: sử dụng `hash_uint64_block` của [blake3](https://github.com/anydb-run/api/tree/main/blake3) để tạo seed trong thanh ghi vô hướng mà không cấp phát, kết hợp `WyRand` nhằm đảm bảo tọa độ trúng nhất quán giữa các backend
- Nền ánh sáng trời và xử lý lô hạt: phân bố hạt dùng mảng cấu trúc để tính trước các thành phần pha sin-cos, backend Native tăng tốc thông qua mở rộng C/SIMD cho NEON trên ARM64 và AVX2 trên x86_64 để vẽ ánh sáng trời và hòa trộn đốm sáng không rẽ nhánh, các backend còn lại chạy theo đường dẫn vô hướng hoặc SWAR và loại bỏ phạm vi không hiển thị theo hộp bao

## Đánh giá hiệu năng

${ ./bench.md }

Cấu hình chương trình chuẩn và phân tích thời gian thực hiện xem tại [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
