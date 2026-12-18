# hix/cookie/psl

Pelanjutan penyelesaian domain berdaftar dan dasar domain Cookie berdasarkan Senarai Sufi Awam.

Menggunakan pustaka rule terbina masuk untuk membuang sufi awam berperingkat pelbagai dan mengesahkan port serta aksara haram, menyediakan dasar `CookieDomain` bagi [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) untuk perkongsian Cookie automatik merentasi subdomain.

## Contoh Penggunaan

Daftarkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Ekstrak domain berdaftar permintaan secara automatik dan kongsi Cookie peranti:

```moonbit
// Tetapkan Domain Cookie untuk api.example.com.cn kepada example.com.cn secara automatik
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Uraikan dan sahkan domain berdaftar secara berasingan
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Penerangan Antaramuka

- `auto_tld()`: Mengembalikan dasar `@cookie.CookieDomain` yang mengira domain berdaftar eTLD+1 secara dinamik berdasarkan domain permintaan; kembali kepada Host-Only apabila bertemu domain label tunggal, IP, atau sufi awam tulen
- `fixed(domain)`: Mengesahkan sama ada input merupakan domain berdaftar yang sah dan bukan sufi awam; jika lulus, bina `@cookie.CookieDomain` tetap; jika tidak, lontar `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Menyelesaikan eTLD+1 yang sepadan dengan nama hos ternormal (buang port, titik akhir, dan tukar kepada huruf kecil); kembalikan `None` jika input ialah IP, localhost, sufi awam tulen, atau tidak sah secara sintaks
