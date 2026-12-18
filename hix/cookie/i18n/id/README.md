# hix/cookie

Middleware untuk penerbitan Cookie perangkat stateless (nama default `i`), perpanjangan otomatis, dan ekstraksi identitas pengguna secara asinkron.

Setiap identitas perangkat dikodekan dari 16 byte acak kriptografis dan 3 byte hari penerbitan menjadi string base64url 26 karakter; pada kunjungan pertama otomatis diterbitkan Cookie `HttpOnly` berumur panjang, dan setelah mencapai interval perpanjangan otomatis diperpanjang secara bergulir, sekaligus mendukung pemuatan lambat ID sesi pengguna sesuai kebutuhan.

Jika perlu mengekstrak domain yang dapat didaftarkan eTLD+1 secara otomatis berdasarkan daftar sufiks publik agar Cookie dapat dibagikan lintas subdomain, gunakan bersama [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Contoh Penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigurasikan middleware dan ekstrak identitas perangkat serta pengguna dalam fungsi handler RPC:

```moonbit
// Membangun middleware dengan callback pencarian identitas pengguna
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Mengembalikan 0UL berarti tamu, nonnol berarti ID pengguna yang sudah masuk
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Ekstrak sesuai kebutuhan dalam fungsi handler RPC (hasil dalam batch yang sama otomatis di-cache)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Penjelasan Antarmuka

### Middleware dan Strategi Domain

- `CookieI()`: membangun middleware Cookie perangkat default (nama `"i"`, hanya domain saat ini, perpanjangan default 12 hari)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: membangun dan memasang callback resolusi identitas pengguna asinkron; yang kedua juga menerima `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: mengonfigurasi nama Cookie, strategi domain, atribut `Secure`, dan apakah memercayai `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: mengatur interval perpanjangan dan sumber jam
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: mengatur atau mengganti resolver identitas pengguna asinkron untuk instans yang sudah ada
- `CookieI::wrap(next)`: mengimplementasikan `@srv.Layer`, menyuntikkan identitas perangkat dan callback pencarian ke atribut permintaan serta menulis `Set-Cookie` sesuai kebutuhan
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: mendefinisikan strategi `Domain` Host-Only, domain tetap, atau resolusi kustom

### Ekstraksi Identitas dan Tipe Data

- `extract_device(ctx)`: mengekstrak `DeviceId` untuk batch saat ini; jika middleware belum dipasang, menghasilkan identitas baru sementara
- `extract_guest_uid(ctx)`: memanggil callback pencarian yang dikonfigurasi untuk mengekstrak `GuestUid` (0 jika belum masuk), dan berbagi cache dalam batch dengan `extract_uid`
- `extract_uid(ctx)`: mengekstrak `Uid` pengguna yang sudah masuk; jika pencarian mengembalikan `0`, melempar error status `NeedSignin`
- `DeviceId`: menyediakan `to_bytes()`, `to_base64()` (kunci routing 22 karakter), `is_new()`, dan `is_renewed()`
- `Uid` / `GuestUid`: tipe pembungkus identitas pengguna; ambil identitas `UInt64` melalui `val()`
- `CookieError`: error validasi konfigurasi, mencakup `BadDomain`, `BadName`, dan `message()`

### Helper Pengodean dan Konstanta

- `b64url_encode(data)` / `b64url_decode(str)`: pengodean dan pengodean balik base64url tanpa padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: helper normalisasi domain dan validasi sintaks
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: konstanta nama default Cookie, detik perpanjangan default, jumlah byte identitas perangkat, dan batas masa berlaku
