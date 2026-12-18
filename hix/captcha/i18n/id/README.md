# hix/captcha

Middleware CAPTCHA berbasis klik dan enkapsulasi protokol wire untuk server RPC `hix`.

Setelah middleware rute HTTP dipasang, pengiriman soal melalui `POST /captcha` ditangani secara otomatis. Saat fungsi pemroses RPC memanggil `extract_captcha`, koordinat klik pengguna didekode dari payload ekstensi permintaan batch, verifikasi tingkat rendah dipanggil, dan jika verifikasi gagal atau data tidak tersedia, soal baru beserta frame status `Captcha` dikirim secara otomatis.

Mesin CAPTCHA partikel tingkat rendah dapat dilihat di [captcha](https://github.com/anydb-run/api/tree/main/captcha), penyimpanan seed stateless berbasis Valkey/Redis dapat dilihat di [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Pasang middleware CAPTCHA dan ekstrak verifikasi pada endpoint RPC yang dilindungi:

```moonbit
// Inisialisasi instans CAPTCHA tingkat rendah dan pasang middleware (secara default mendengarkan POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Panggil extractor di dalam antarmuka RPC yang memerlukan verifikasi manusia-mesin
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Deskripsi antarmuka

### Middleware dan extractor

- `DEFAULT_CAPTCHA_PATH`: jalur rute default untuk pembuatan tantangan, yaitu `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: ukuran maksimum payload ekstensi untuk jawaban klik yang diizinkan
- `CaptchaLayer(cap, path?)`: mengimplementasikan `@srv.Layer`, mencegat `POST <path>`, mengembalikan tantangan berkode `icode`, dan menetapkan `Cache-Control: no-store`; sekaligus menyuntikkan backend verifikasi untuk RPC hilir
- `Captcha()`: tipe penanda bahwa CAPTCHA telah lolos verifikasi
- `extract_captcha(ctx)`: mendekode jawaban klik dari `ctx.captcha_answer()` dan melakukan verifikasi (hanya diverifikasi sekali per batch); jika data tidak tersedia atau verifikasi gagal, tantangan baru dihasilkan dan `Status(Captcha, ...)` dengan payload berkode dilemparkan

### Bantuan protokol wire dan pengodean

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: tipe pembungkus untuk seed CAPTCHA berukuran tetap 16 byte
- `WireKind` / `WireRound` / `WireChallenge`: struktur protokol wire untuk tantangan yang selaras dengan `Captcha.hix` di frontend, mendukung `icode_encode()` dan `icode_decode(bytes, limit?)`
- `ClickAnswer`: struktur jawaban yang dikirim dari frontend, berisi `seed` dan array koordinat `clicks`
- `encode_challenge(ch)`: mengubah `@captcha.Challenge` menjadi `WireChallenge` lalu mengodekannya menjadi byte
- `decode_click_answer(bytes)`: mendekode jawaban klien dan mengembalikan `(seed, Array[@captcha.Click])`
