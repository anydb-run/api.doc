# hix/captcha/vk

Storan backend benih CAPTCHA klik tanpa keadaan berasaskan Redis / Valkey.

Melaksanakan ciri `Store` bagi [captcha](https://github.com/anydb-run/api/tree/main/captcha): menulis benih heksadesimal cabaran yang telah dikeluarkan ke Valkey atau Redis sebagai kunci berserta TTL, dan melaksanakan pemadaman atomik semasa pengesahan untuk menghalang main semula; sesuai untuk perkhidmatan berbilang instans dan penggunaan tanpa keadaan Cloudflare Workers.

Untuk perisian tengah CAPTCHA dan pembungkusan protokol wayar, rujuk [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha); untuk klien Valkey, rujuk [vk](https://github.com/anydb-run/api/tree/main/vk).

## Contoh penggunaan

Import dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Hantar mana-mana instans klien yang melaksanakan `@vk_client.Executor` untuk membina storan dan menyambungkannya kepada perkhidmatan CAPTCHA:

```moonbit
// Bina storan menggunakan klien Valkey atau klien Peer (awalan kunci lalai ialah "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Penerangan antara muka

- `VkCaptchaStore(exec, prefix?)`: Membina storan CAPTCHA berasaskan `@vk_client.Executor`, dengan awalan kunci lalai `"cap:"`
- `Store::put(seed, ttl_s~)`: Melaksanakan `SET <prefix><hex_seed> 1 EX <ttl_s>` untuk menulis benih yang menunggu pengesahan
- `Store::del(seed)`: Melaksanakan `DEL <prefix><hex_seed>` untuk menggunakan benih dan mengembalikan sama ada ia wujud; sebarang anomali penghantaran atau protokol pada lapisan bawah akan ditukar secara seragam kepada `StoreError`
