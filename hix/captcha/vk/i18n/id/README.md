# hix/captcha/vk

Backend penyimpanan benih CAPTCHA klik stateless berbasis Redis / Valkey.

Mengimplementasikan trait `Store` dari [captcha](https://github.com/anydb-run/api/tree/main/captcha), menulis benih heksadesimal dari tantangan yang telah diterbitkan ke Valkey atau Redis sebagai kunci dengan TTL, serta melakukan penghapusan atomik saat verifikasi untuk mencegah replay. Cocok untuk layanan multi-instan dan deployment stateless di Cloudflare Workers.

Lihat [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) untuk middleware CAPTCHA dan pengemasan protokol wire, serta [vk](https://github.com/anydb-run/api/tree/main/vk) untuk klien Valkey.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Teruskan instans klien apa pun yang mengimplementasikan `@vk_client.Executor` untuk membuat penyimpanan dan menghubungkannya ke layanan CAPTCHA:

```moonbit
// Buat penyimpanan menggunakan klien Valkey atau klien Peer (awalan kunci default "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Deskripsi antarmuka

- `VkCaptchaStore(exec, prefix?)`: Membuat penyimpanan CAPTCHA berbasis `@vk_client.Executor`, dengan awalan kunci default `"cap:"`
- `Store::put(seed, ttl_s~)`: Menjalankan `SET <prefix><hex_seed> 1 EX <ttl_s>` untuk menulis benih yang akan diverifikasi
- `Store::del(seed)`: Menjalankan `DEL <prefix><hex_seed>` untuk mengonsumsi benih dan mengembalikan status keberadaannya. Kesalahan transmisi atau protokol di lapisan bawah dikonversi secara seragam menjadi `StoreError`
