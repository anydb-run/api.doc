# hix/cookie/psl

Ekstensi strategi domain Cookie dan resolusi domain registrable berbasis daftar akhiran publik.

Menggunakan pustaka aturan bawaan untuk memisahkan akhiran publik multi-level serta memvalidasi port dan karakter ilegal, menyediakan strategi `CookieDomain` untuk berbagi Cookie otomatis lintas subdomain di [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Contoh Penggunaan

Dimuatkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Ekstrak otomatis domain registrable dari permintaan dan bagikan Cookie perangkat:

```moonbit
// Atur Cookie Domain dari api.example.com.cn menjadi example.com.cn secara otomatis
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Uraikan dan validasi domain registrable secara terpisah
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Deskripsi Antarmuka

- `auto_tld()`: mengembalikan strategi `@cookie.CookieDomain` yang menghitung eTLD+1 domain registrable secara dinamis berdasarkan domain permintaan, dan jatuh kembali ke Host-Only saat bertemu domain label tunggal, IP, atau akhiran publik murni
- `fixed(domain)`: memvalidasi apakah input merupakan domain registrable yang sah dan bukan akhiran publik; jika lolos, membangun `@cookie.CookieDomain` tetap, jika tidak akan melempar `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: menguraikan eTLD+1 yang sesuai dengan nama host terstandarisasi (menghapus port, titik akhir, dan mengubah menjadi huruf kecil); mengembalikan `None` jika input berupa IP, localhost, akhiran publik murni, atau sintaks tidak valid
