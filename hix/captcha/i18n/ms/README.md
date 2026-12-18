# hix/captcha

Middleware CAPTCHA berasaskan klik dan pembungkusan protokol talian untuk pelayan RPC `hix`.

Selepas memasang middleware laluan HTTP, ia secara automatik mengendalikan penghantaran soalan `POST /captcha`, dan apabila fungsi pemprosesan RPC memanggil `extract_captcha`, ia menyahkod koordinat klik pengguna daripada muatan lanjutan permintaan pukal, memanggil pengesahan peringkat bawah, dan secara automatik menghantar soalan baharu serta bingkai status `Captcha` jika gagal atau tiada data.

Enjin CAPTCHA zarah peringkat bawah boleh dirujuk di [captcha](https://github.com/anydb-run/api/tree/main/captcha), manakala penyimpanan benih tanpa keadaan berasaskan Valkey/Redis boleh dirujuk di [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Contoh penggunaan

Import dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Pasang middleware CAPTCHA dan ekstrak pengesahan pada titik akhir RPC yang dilindungi:

```moonbit
// Mulakan instans CAPTCHA peringkat bawah dan pasang middleware (lalai mendengar POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Panggil pengekstrak di dalam antara muka RPC yang memerlukan pengesahan manusia-mesin
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Penerangan antara muka

### Middleware dan pengekstrak

- `DEFAULT_CAPTCHA_PATH`: Laluan penjanaan cabaran lalai `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Saiz bait maksimum yang dibenarkan untuk muatan lanjutan jawapan klik
- `CaptchaLayer(cap, path?)`: Melaksanakan `@srv.Layer`, memintas `POST <path>` untuk mengembalikan cabaran pengekodan `icode` dan menetapkan `Cache-Control: no-store`, serta menyuntik backend pengesahan untuk RPC hiliran
- `Captcha()`: Jenis penanda untuk CAPTCHA yang telah disahkan
- `extract_captcha(ctx)`: Menyahkod jawapan klik daripada `ctx.captcha_answer()` dan mengesahkannya (hanya sahkan sekali bagi setiap pukal); jika tiada atau pengesahan gagal, ia menjana cabaran baharu dan melontarkan `Status(Captcha, ...)` dengan muatan pengekodan

### Bantuan protokol talian dan pengekodan

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Jenis pembungkus untuk benih CAPTCHA sepanjang 16 bait tetap
- `WireKind` / `WireRound` / `WireChallenge`: Struktur protokol talian cabaran yang selaras dengan `Captcha.hix` bahagian hadapan, menyokong `icode_encode()` dan `icode_decode(bytes, limit?)`
- `ClickAnswer`: Struktur jawapan yang dihantar oleh bahagian hadapan, mengandungi `seed` dan tatasusunan koordinat `clicks`
- `encode_challenge(ch)`: Menukar `@captcha.Challenge` kepada `WireChallenge` dan mengekodkannya kepada bait
- `decode_click_answer(bytes)`: Menyahkod jawapan klien dan mengembalikan `(seed, Array[@captcha.Click])`
